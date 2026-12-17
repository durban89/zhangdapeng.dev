+++
title = "Diagnosing Long-Running Laravel Scheduled Tasks with ps and strace"
slug = "diagnose-long-running-laravel-scheduled-tasks"
date = 2026-12-18T10:00:00+08:00
lastmod = 2026-12-18T10:00:00+08:00
description = "Learn how to investigate long-running Laravel scheduled tasks on Linux using ps, process relationships, and strace to distinguish a stuck process from an intentional background worker."
tags = ["Laravel", "Linux", "PHP", "Process Management", "Debugging"]
categories = ["Development", "Linux"]

toc = true

image = "cover.png"
image_alt = "Diagnosing long-running Laravel scheduled tasks on Linux using ps and strace, with terminal process information, MySQL communication, and background worker monitoring."

+++

# Diagnosing Long-Running Laravel Scheduled Tasks with ps and strace

When investigating a Laravel scheduled task that appears to have been running for several hours, it is easy to assume that the process is stuck.

However, a long-running process does not necessarily indicate a problem. Some scheduled commands are designed to operate continuously, periodically querying a database and processing new tasks whenever they become available.

In this article, we will investigate a real-world Laravel scheduled task using Linux commands such as `ps`, `strace`, and `nanosleep` to understand what the process is actually doing.

## 1. Understanding the Process Information

Suppose you run:

```bash
ps -ef | grep qeeniao:push-message
```

And get the following output:

```text
nobody 943268 897747 0 Dec15 ? 00:00:00 sh -c (touch /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840; '/usr/local/bin/php' 'artisan' qeeniao:push-message 0; rm /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840) > '/dev/null' 2>&1 &

nobody 943270 943268 0 Dec15 ? 00:00:02 /usr/local/bin/php artisan qeeniao:push-message 0
```

There are two processes here:

| PID | Process | Description |
|---|---|---|
| 943268 | `sh -c` | Parent shell process |
| 943270 | `php artisan` | Actual Laravel command |

The relationship is:

```text
943268 (sh)
    |
    └── 943270 (PHP)
            |
            └── qeeniao:push-message 0
```

The PHP process is the one actually executing the Laravel command.

### Understanding the ps Time Columns

The `ps -ef` output contains several important fields:

| Field | Meaning |
|---|---|
| UID | User running the process |
| PID | Process ID |
| PPID | Parent process ID |
| C | CPU utilization indicator |
| STIME | Process start time |
| TTY | Associated terminal |
| TIME | Accumulated CPU time |
| CMD | Command being executed |

One particularly important distinction is between `STIME` and `TIME`.

For example:

```text
Dec15 ? 00:00:02
```

- `Dec15` means the process started on December 15.
- `00:00:02` means the process has accumulated only two seconds of CPU time.

**TIME is not the total time the process has been running.**

A process can run for 16 hours while consuming only two seconds of CPU time, especially when it spends most of its time waiting for database responses or sleeping.

## 2. Checking the Exact Process Start Time

To determine exactly when the process started and how long it has been running, use:

```bash
ps -eo pid,lstart,etime,cmd | grep 943270
```

Example output:

```text
943270 Tue Dec 15 18:32:01 2026 16:03:52 /usr/local/bin/php artisan qeeniao:push-message 0
```

The two important fields are:

- `lstart`: Exact process start time.
- `etime`: Total elapsed time since the process started.

In this example, the PHP process has been running for more than 16 hours.

However, this information alone does not prove that the process is stuck.

We need to inspect what it is actually doing.

## 3. Using strace to Investigate the Process

Linux provides `strace`, a useful tool for observing system calls made by a running process.

Attach it to the PHP process:

```bash
strace -p 943270
```

The output may look similar to this:

```text
sendto(7, "...select * from `push_message`...", 146, MSG_DONTWAIT, NULL, 0) = 146

poll([{fd=7, events=POLLIN|POLLERR|POLLHUP}], 1, 86400000) = 1

recvfrom(7, "...", 120, MSG_DONTWAIT, NULL, NULL) = 120

poll([{fd=7, events=POLLIN|POLLERR|POLLHUP}], 1, 86400000) = 1

recvfrom(7, "...", 165, MSG_DONTWAIT, NULL, NULL) = 165

...

nanosleep({tv_sec=10, tv_nsec=0}
```

Although the output looks complicated, several system calls provide useful clues.

### 3.1 sendto: Sending a Database Query

```text
sendto(7, "...select * from `push_message`...", ...)
```

This indicates that the process is sending data through file descriptor 7.

The visible SQL fragment suggests that PHP is communicating with MySQL and executing a query involving the `push_message` table.

### 3.2 poll: Waiting for Data

```text
poll([{fd=7, events=POLLIN|POLLERR|POLLHUP}], 1, 86400000) = 1
```

`poll()` monitors file descriptors for events.

In this example:

- `POLLIN` means the descriptor is ready for reading.
- `POLLERR` indicates an error condition.
- `POLLHUP` indicates a hangup.
- `86400000` is the timeout in milliseconds, equivalent to 24 hours.

The process is waiting for activity on the database connection.

This does not mean that it is necessarily waiting for 24 hours. The call can return as soon as the monitored descriptor becomes ready.

### 3.3 recvfrom: Receiving Database Responses

```text
recvfrom(7, "...", 165, MSG_DONTWAIT, NULL, NULL) = 165
```

This indicates that data is being received from the socket.

The returned data contains MySQL protocol information, which can include column definitions and query results.

The process is actively communicating with the database rather than simply remaining inactive.

### 3.4 nanosleep: Sleeping for 10 Seconds

The most interesting line is:

```text
nanosleep({tv_sec=10, tv_nsec=0}
```

This indicates that the process is requesting a sleep interval of 10 seconds.

Combined with the database queries observed earlier, this strongly suggests a polling-based execution pattern:

1. Query the database for pending messages.
2. Process available messages.
3. Wait for 10 seconds when no immediate work is available.
4. Query the database again.
5. Repeat the process.

This is a common implementation pattern for lightweight background workers.

Note that a single `nanosleep()` observation does not independently prove an infinite loop. To confirm the behavior, inspect the Laravel command implementation or observe repeated query-and-sleep cycles.

## 4. Why Does the Process Run for So Long?

The command:

```bash
php artisan qeeniao:push-message 0
```

appears to behave like a continuously running background worker.

Instead of executing once and exiting, it periodically checks the database for new messages.

Conceptually, its implementation might look like this:

```php
while (true) {
    $messages = DB::table('push_message')
        ->where('status', 0)
        ->get();

    if ($messages->isNotEmpty()) {
        foreach ($messages as $message) {
            // Process pending messages
        }
    }

    sleep(10);
}
```

This is an illustrative example, not the actual implementation of the command.

A worker implemented this way is expected to remain alive until it is explicitly stopped or encounters an error.

This explains several observations:

- The process can run for many hours.
- CPU consumption can remain extremely low.
- Database queries continue periodically.
- The process may spend most of its lifetime sleeping.

Therefore, a long elapsed time does not automatically mean that the process is deadlocked or unresponsive.

## 5. Understanding Laravel's Scheduled Command Wrapper

The parent shell process contains a command similar to:

```bash
sh -c (
    touch /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840;

    '/usr/local/bin/php' 'artisan' 'qeeniao:push-message' 0;

    rm /var/www/qeeniao-crontab/storage/framework/schedule-f71a37a22341efc6dc263803c02e70cc4cf65840
) > '/dev/null' 2>&1 &
```

This wrapper performs three operations:

1. Creates a temporary scheduling-related file.
2. Executes the Laravel Artisan command.
3. Removes the file after the command exits.

The `&` at the end runs the command in the background.

An important detail: this `schedule-<hash>` file is associated with Laravel's background scheduling execution. It should not automatically be interpreted as the cache mutex created by `withoutOverlapping()`.

Because the shell executes the commands sequentially, the `rm` command will not run until the PHP command finishes.

If the PHP command is intentionally designed to run forever, the shell process and its associated scheduling file can also remain present indefinitely.

### Why This Matters

If a continuously running worker is launched through Laravel's scheduler using background execution, it may not behave like an ordinary short-lived scheduled task.

Depending on the scheduling configuration and Laravel version, the background execution mutex can remain occupied while the command is still running.

This can affect subsequent scheduled executions.

For this reason, continuously running workers and periodically executed scheduled commands should generally be designed and managed separately.

## 6. How to Distinguish a Stuck Process from a Normal Worker

When investigating a long-running PHP process, do not rely on elapsed time alone.

Use multiple indicators.

| Indicator | Possible interpretation |
|---|---|
| High CPU usage | Intensive computation or a busy loop |
| Very low CPU usage | Sleeping, waiting, or idle polling |
| Repeated database queries | Periodic database polling |
| Repeated `nanosleep()` | Intentional waiting between iterations |
| Long-running `poll()` | Waiting for socket activity |
| Repeated network errors | Possible external service connectivity problem |
| No progress in business data | Possible application-level issue |

You can also inspect the process state:

```bash
ps -o pid,ppid,stat,%cpu,%mem,etime,time,cmd -p 943270
```

Useful fields include:

- `STAT`: Current process state.
- `%CPU`: CPU utilization.
- `%MEM`: Memory utilization.
- `ETIME`: Total elapsed time.
- `TIME`: Accumulated CPU time.

For additional investigation, you can inspect open file descriptors:

```bash
ls -l /proc/943270/fd/
```

Or examine the process's current system calls:

```bash
cat /proc/943270/syscall
```

These commands help determine whether the process is communicating with a database, waiting on a socket, or sleeping.

## 7. Recommended Improvements for Laravel Background Workers

If a command is intended to run continuously, it is better to manage it as a dedicated background service instead of treating it as a normal scheduled task.

Consider the following improvements.

### Use Supervisor

Supervisor can manage long-running PHP processes and automatically restart them when they exit unexpectedly.

Example configuration:

```ini
[program:qeeniao-push-message]
command=/usr/local/bin/php /var/www/qeeniao-crontab/artisan qeeniao:push-message 0
directory=/var/www/qeeniao-crontab
autostart=true
autorestart=true
user=nobody
redirect_stderr=true
stdout_logfile=/var/log/qeeniao-push-message.log
stopwaitsecs=60
```

Make sure the configured user has the necessary permissions to access the Laravel application, logs, and storage directories.

### Add Proper Logging

Avoid redirecting all output to `/dev/null` when investigating background tasks.

Instead, record important events:

```php
Log::info('Push message worker started');

Log::info('Checking pending messages');

Log::info('Push message worker sleeping');
```

Logging helps identify whether the worker is processing messages, waiting for new data, or encountering errors.

### Add Connection and Request Timeouts

If the worker communicates with MySQL or external HTTP services, configure appropriate connection and request timeouts.

Without timeouts, a worker can remain blocked while waiting for an unavailable service.

### Implement Graceful Shutdown

A continuously running worker should support graceful termination rather than relying exclusively on `kill -9`.

For example, implement a shutdown mechanism that allows the current operation to finish before the process exits.

This is particularly important when processing messages or performing operations that should not be interrupted midway.

## Conclusion

A Laravel scheduled command running for many hours is not necessarily a malfunctioning process.

In this investigation, the process information and `strace` output provided several important clues:

1. `ps` identified the parent shell and the actual PHP process.
2. `lstart` and `etime` revealed the real process start time and elapsed duration.
3. `sendto()` and `recvfrom()` showed communication with the MySQL database.
4. `poll()` showed that the process was waiting for socket activity.
5. `nanosleep()` revealed a 10-second sleep interval.

Together, these observations strongly indicate that `qeeniao:push-message` behaves like a polling-based background worker rather than a command that executes once and exits.

The key lesson is simple:

**A long-running process is not necessarily a stuck process. Always inspect its actual system calls and application logic before deciding to terminate it.**

Linux tools such as `ps` and `strace` make it much easier to understand what a background PHP process is doing without prematurely interrupting a potentially healthy service.