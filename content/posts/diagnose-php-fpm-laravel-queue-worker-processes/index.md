+++
title = "Diagnosing PHP-FPM and Laravel Queue Worker Processes on Linux"
slug = "diagnose-php-fpm-laravel-queue-worker-processes"
date = 2026-12-09T10:00:00+08:00
lastmod = 2026-12-09T10:00:00+08:00
description = "Learn how to analyze Linux process memory usage, identify PHP-FPM and Docker processes, troubleshoot Laravel scheduler accumulation, and optimize queue workers with Supervisor."
tags = ["Linux", "PHP", "Laravel", "Docker", "Supervisor", "Performance"]
categories = ["Development"]
draft = false

toc = true

image = "cover.png"
image_alt = "Diagnosing PHP-FPM and Laravel queue worker processes on Linux, featuring a terminal process monitor, Docker, PHP, Laravel, and server performance analysis."
+++

# Diagnosing PHP-FPM and Laravel Queue Worker Processes on Linux

When monitoring a Linux server with `htop` or `top`, you may notice multiple PHP-related processes consuming memory:

- Multiple `dockerd` entries.
- Several `php-fpm: pool www` workers.
- Repeated `php artisan schedule:run` processes.
- Long-running `php artisan queue:work` processes.

These processes do not necessarily indicate a problem. Some are expected background services, while others may reveal configuration issues, blocked database connections, or improperly managed queue workers.

This guide explains how to identify these processes, understand their resource usage, and troubleshoot common Laravel performance problems.

## 1. Understanding Docker Daemon Threads

You may see output similar to this in `htop`:

```text
19248 root 20 0 2019M 63340 5364 S 0.0 0.8 13:00.49 dockerd
19249 root 20 0 2019M 63340 5364 S 0.0 0.8 2:44.96 dockerd
19250 root 20 0 2019M 63340 5364 S 0.0 0.8 18:56.08 dockerd
```

These entries may look like multiple Docker daemon processes, but they can actually be threads belonging to the same `dockerd` process.

Docker is written in Go, and its runtime creates multiple operating system threads to handle networking, container management, garbage collection, and other operations.

### Understanding the memory columns

| Column | Meaning |
|---|---|
| VIRT | Total virtual address space |
| RES | Resident physical memory |
| SHR | Shared memory |
| CPU% | Current CPU utilization |
| MEM% | Percentage of physical memory used |
| TIME+ | Accumulated CPU time |

For example:

```text
VIRT: 2019M
RES: 63340 KB
SHR: 5364 KB
```

The important value is `RES`, which represents approximately 61.8 MB of resident memory.

Do not multiply this value by the number of displayed threads. Threads share the same process address space, so their memory figures are not independent allocations.

The large `VIRT` value also does not mean Docker is consuming 2 GB of physical RAM.

### Hide threads in htop

If you only want to see individual processes:

1. Start `htop`.
2. Press uppercase `H` to toggle user-thread visibility.
3. The thread entries will be hidden when thread display is disabled.

This makes process monitoring easier.

## 2. Understanding PHP-FPM Memory Usage

A PHP-FPM process list may look like this:

```text
827 nobody 20 0 3879M 61316 1088 S 0.0 0.8 1h54:03 php-fpm: pool www
826 nobody 20 0 3879M 59820 1096 S 0.0 0.8 1h53:59 php-fpm: pool www
834 nobody 20 0 3878M 59312 1132 S 0.0 0.8 1h54:20 php-fpm: pool www
```

Unlike Docker threads, PHP-FPM workers are independent processes.

Each worker has its own process memory, although some memory mappings may be shared.

If eight workers each consume approximately 58 MB of resident memory, their combined resident memory can be substantial.

### Why PHP-FPM workers retain memory

PHP-FPM workers are designed to process multiple requests during their lifetime.

A typical lifecycle looks like this:

1. A worker receives a PHP request.
2. The application allocates memory for arrays, database results, objects, and other data.
3. The request finishes.
4. PHP releases request-level allocations internally.
5. The worker may retain allocated memory for reuse instead of immediately returning all memory to the operating system.

As a result, a worker that previously handled a memory-intensive request may continue showing relatively high memory usage.

### Prevent excessive memory retention

PHP-FPM provides the `pm.max_requests` setting.

Edit the PHP-FPM pool configuration, commonly named `www.conf`:

```ini
pm.max_requests = 500
```

This tells PHP-FPM to recycle a worker after it has processed 500 requests.

The master process automatically creates a replacement worker.

If you use dynamic process management, you can also adjust:

```ini
pm.max_spare_servers = 4
```

This controls the maximum number of idle workers retained by the pool.

The actual values should be based on traffic, available memory, and average worker memory consumption.

## 3. Determine Whether PHP-FPM Runs on the Host or Inside Docker

When multiple PHP environments exist on a server, it is important to determine where a process actually runs.

For example, a process running as `nobody` does not automatically mean it belongs to Docker.

The most reliable way to identify its environment is to inspect its cgroup information.

### Check the process cgroup

Use the process ID from `htop`:

```bash
cat /proc/827/cgroup
```

A host-level PHP-FPM service may return:

```text
11:devices:/system.slice/php-fpm.service
8:memory:/system.slice/php-fpm.service
1:name=systemd:/system.slice/php-fpm.service
```

This indicates that systemd manages the process through `php-fpm.service`.

A Docker process may return:

```text
11:devices:/docker/01aa6624de46bdf2a927da508c8c9e29...
8:memory:/docker/01aa6624de46bdf2a927da508c8c9e29...
```

The `/docker/` path and container ID indicate that the process belongs to a Docker container.

### Find the corresponding Docker container

Extract the container ID and inspect it:

```bash
CID=$(grep -oE '[0-9a-f]{64}' /proc/827/cgroup | head -n 1 | cut -c1-12)

docker ps -a --filter "id=$CID"
```

You can also inspect the process hierarchy:

```bash
pstree -sp 827
```

A process running under `containerd-shim` is another indication that it belongs to a container.

### Check whether host-level PHP-FPM is still needed

If your applications have migrated to Docker, an old host-level PHP-FPM service may no longer be necessary.

First, inspect its listening sockets:

```bash
ss -tlpn | grep php-fpm
```

Also check your Nginx or OpenResty configuration to determine whether any website still forwards PHP requests to this service.

If you confirm that it is unused, stop and disable it:

```bash
sudo systemctl stop php-fpm
sudo systemctl disable php-fpm
```

Do not disable the service until you have verified that no website depends on it.

## 4. Troubleshooting Accumulating Laravel Scheduler Processes

Another common issue is seeing many instances of:

```text
php artisan schedule:run
```

For example:

```text
18740 root 20 0 138M 46976 15264 S 0.0 0.6 0:00.36 php artisan schedule:run
19186 root 20 0 138M 46976 15264 S 0.0 0.6 0:00.32 php artisan schedule:run
22054 root 20 0 138M 46976 15264 S 0.0 0.6 0:00.27 php artisan schedule:run
```

Laravel's scheduler is commonly triggered once per minute through Cron:

```cron
* * * * * cd /path/to/project && php artisan schedule:run >> /dev/null 2>&1
```

Cron starts a new scheduler process every minute.

Normally, each process finishes quickly. However, if a scheduler invocation gets blocked by a database connection, network request, or long-running command, it may remain alive when the next invocation starts.

This can result in multiple scheduler processes accumulating.

### Check how long processes have been running

Use:

```bash
ps -eo pid,lstart,etime,cmd | grep "schedule:run"
```

The important fields are:

- `PID`: Process ID.
- `STARTED`: Process start time.
- `ELAPSED`: Actual elapsed runtime.
- `CMD`: Executed command.

For example:

```text
18740 Wed Dec  2 01:10:01 2026 46:12 php artisan schedule:run
```

This process has been running for more than 46 minutes, which is unusual for a normal scheduler invocation.

### Understand withoutOverlapping()

Laravel provides `withoutOverlapping()` to prevent a scheduled task from running while its previous instance is still executing.

```php
$schedule->command('your:command')
    ->everyMinute()
    ->withoutOverlapping();
```

You can also specify the lock expiration time in minutes:

```php
$schedule->command('your:command')
    ->everyMinute()
    ->withoutOverlapping(10);
```

However, an important distinction exists:

**`withoutOverlapping()` prevents overlapping executions of a scheduled task. It does not prevent Cron from starting another `schedule:run` process.**

If the scheduler itself gets stuck during application initialization, database access, or cache lock operations, new scheduler processes may still accumulate.

### Investigate blocked scheduler processes

Run the scheduler manually with verbose output:

```bash
php artisan schedule:run -vvv
```

Observe whether it gets stuck before executing a scheduled task or after printing a specific task name.

Also inspect running Artisan processes:

```bash
ps aux | grep artisan
```

Pay particular attention to:

- Database connection failures.
- Redis or cache connection problems.
- Long-running external HTTP requests.
- Scheduled commands that never finish.
- Tasks without appropriate timeout protection.

### Use flock as an additional safeguard

You can prevent concurrent scheduler invocations at the Cron level using Linux `flock`:

```cron
* * * * * /usr/bin/flock -xn /tmp/laravel-schedule.lock -c "php /path/to/project/artisan schedule:run >> /dev/null 2>&1"
```

The non-blocking lock ensures that a new scheduler invocation exits immediately if another invocation is still running.

This is an additional safeguard, not a replacement for fixing the underlying blocking operation.

## 5. Identify Whether an Artisan Process Runs Inside Docker

You can use the same cgroup method to determine whether a Laravel process belongs to Docker.

For example:

```bash
cat /proc/29989/cgroup
```

If the output contains:

```text
/docker/01aa6624de46bdf2a927da508c8c9e29...
```

the process runs inside a Docker container.

Find the container:

```bash
docker ps --filter "id=01aa6624de46"
```

If the container is stopped, include `-a`:

```bash
docker ps -a --filter "id=01aa6624de46"
```

### Enter the container

Use:

```bash
docker exec -it 01aa6624de46 /bin/bash
```

If Bash is unavailable:

```bash
docker exec -it 01aa6624de46 /bin/sh
```

Inspect processes:

```bash
ps -ef
```

If `pstree` is installed:

```bash
pstree -ap
```

Check Cron configuration:

```bash
crontab -l

cat /etc/crontab

ls -la /etc/cron.d/
```

You can also inspect Laravel's registered scheduled tasks:

```bash
php artisan schedule:list
```

Then execute a scheduler run manually:

```bash
php artisan schedule:run -v
```

This helps identify whether the problem originates from Cron, Laravel's scheduler, or an individual scheduled command.

## 6. Understand Laravel Queue Worker Processes

Consider this process:

```text
6573 nobody 20 0 269M 40372 9824 S 0.0 0.5 0:00.97 php /path/to/artisan queue:work --queue=update-vip-service --sleep=3 --tries=3 --daemon
```

This is a Laravel queue worker.

Its command is:

```bash
php artisan queue:work \
    --queue=update-vip-service \
    --sleep=3 \
    --tries=3 \
    --daemon
```

Unlike `schedule:run`, a queue worker is designed to remain alive.

### Why does queue:work keep running?

A queue worker generally follows this lifecycle:

1. Load the Laravel application.
2. Connect to the configured queue backend.
3. Check for available jobs.
4. Process a job when one is available.
5. Sleep for the configured interval when the queue is empty.
6. Repeat indefinitely.

In this example:

```bash
--sleep=3
```

The worker waits three seconds when no jobs are available.

Therefore, seeing a queue worker in the `S` (sleeping) state with almost zero CPU usage is usually normal.

The `--daemon` option is also not necessarily required in modern Laravel versions. The `queue:work` command already uses a long-running worker model.

### Check whether the worker is managed by Supervisor

Before killing a queue worker, check whether Supervisor manages it:

```bash
supervisorctl status
```

If the worker is managed by Supervisor, stopping it directly with `kill` may cause Supervisor to start it again.

Use:

```bash
supervisorctl stop laravel-vip-worker
```

Replace the program name with the actual name from your Supervisor configuration.

### Gracefully stop a worker

To send a termination signal to a specific process:

```bash
kill 6573
```

For Laravel-managed worker restarts, run:

```bash
php artisan queue:restart
```

This signals workers to exit after finishing their current job. Supervisor can then restart them automatically.

If a process is completely unresponsive, you can use:

```bash
kill -9 6573
```

Use `SIGKILL` only as a last resort because it immediately terminates the process without allowing cleanup.

If you forcibly terminate a worker during job execution, inspect the queue backend and failed jobs afterward. The job may remain reserved until its retry or visibility timeout expires.

## 7. Why You Should Not Start queue:work Inside Laravel Scheduler

A common configuration mistake is starting a permanent queue worker from Laravel's scheduler.

For example:

```php
$schedule->exec('php artisan queue:work --daemon')
    ->everyMinute();
```

This is incorrect because `queue:work` is designed to keep running.

The scheduler normally waits for a scheduled command to finish. A permanent queue worker may never finish.

The result can be:

1. Cron starts `schedule:run`.
2. The scheduler launches `queue:work`.
3. The queue worker continues running indefinitely.
4. The scheduler waits for the worker to finish.
5. Cron starts another `schedule:run` one minute later.
6. More processes accumulate.

**Queue workers should be managed by Supervisor or systemd, not launched directly by Cron or Laravel Scheduler.**

## 8. Manage Laravel Queue Workers with Supervisor

Supervisor is designed to manage long-running processes.

It provides several useful features:

- Automatically starts workers.
- Restarts workers when they exit unexpectedly.
- Supports multiple worker processes.
- Redirects process output to log files.
- Allows workers to be stopped and restarted centrally.

A typical Supervisor configuration looks like this:

```ini
[program:laravel-vip-worker]
process_name=%(program_name)s_%(process_num)02d

command=php /path/to/project/artisan queue:work --queue=update-vip-service --sleep=3 --tries=3 --timeout=60 --max-jobs=1000 --memory=128

autostart=true
autorestart=true
user=nobody

numprocs=2

redirect_stderr=true
stdout_logfile=/var/log/supervisor/vip-worker.log
```

### Understanding important options

| Option | Purpose |
|---|---|
| `--queue` | Specifies which queue to consume |
| `--sleep=3` | Waits three seconds when no jobs are available |
| `--tries=3` | Maximum job attempts |
| `--timeout=60` | Maximum execution time for a job |
| `--max-jobs=1000` | Restarts the worker after processing 1,000 jobs |
| `--memory=128` | Restarts the worker when its memory usage exceeds the configured limit |
| `numprocs=2` | Starts two worker processes |
| `autorestart=true` | Automatically restarts exited workers |

The worker can exit after reaching its job or memory limit. Supervisor then starts a fresh process.

This helps control long-term memory growth.

### Do you need multiple queue workers?

The number of workers should depend on queue volume, job execution time, and available memory.

| Workload | Suggested starting point |
|---|---|
| Low-frequency jobs | 1 worker |
| Moderate queue activity | 2 workers |
| High-frequency or I/O-heavy jobs | 4 or more workers, after testing |

For example, if each worker consumes approximately 50 MB of resident memory, eight workers may consume around 400 MB.

Do not configure more workers than your server can comfortably support.

### Apply Supervisor configuration changes

After editing the configuration, reload Supervisor:

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

Check the worker status:

```bash
sudo supervisorctl status
```

Restart a specific program:

```bash
sudo supervisorctl restart laravel-vip-worker:*
```

## 9. Database Connection Failures Can Cause Process Accumulation

During the investigation described in this guide, the actual cause of the accumulating `schedule:run` processes was a database connection failure.

This is an important lesson: not every long-running PHP process is caused by a memory leak or an infinite loop.

A failed database connection can cause PHP processes to spend a long time waiting for connection attempts or network operations to time out.

For Laravel applications, database connectivity should be checked whenever scheduler or queue processes unexpectedly remain alive.

### Configure database connection timeouts

For PDO MySQL, you can configure a connection timeout in `config/database.php`:

```php
'mysql' => [
    // Other database settings...

    'options' => extension_loaded('pdo_mysql') ? array_filter([
        PDO::ATTR_TIMEOUT => 5,
    ]) : [],
],
```

This sets the PDO MySQL connection timeout to five seconds, where supported by the driver and environment.

Note that connection timeout and query execution timeout are different things. This setting does not guarantee that every database operation will finish within five seconds.

Also make sure that your application handles connection exceptions properly.

### Restart queue workers after database recovery

Long-running queue workers may retain database connections across jobs.

After restoring database connectivity, gracefully restart the workers:

```bash
php artisan queue:restart
```

If Supervisor manages them, it will automatically start replacement workers.

This ensures that workers establish fresh application and database connections.

## 10. A Practical Linux Process Troubleshooting Checklist

When investigating PHP processes consuming excessive memory or remaining alive unexpectedly, use the following commands.

| Task | Command |
|---|---|
| View processes | `htop` |
| Hide threads in htop | `H` |
| View process start time and elapsed time | `ps -eo pid,lstart,etime,cmd` |
| Inspect process cgroup | `cat /proc/PID/cgroup` |
| View process hierarchy | `pstree -sp PID` |
| Find Docker container | `docker ps -a --filter "id=CONTAINER_ID"` |
| Inspect PHP-FPM service | `systemctl status php-fpm` |
| Check PHP-FPM listening sockets | `ss -tlpn \| grep php-fpm` |
| List Laravel scheduled tasks | `php artisan schedule:list` |
| Inspect Artisan processes | `ps aux \| grep artisan` |
| Check Supervisor processes | `supervisorctl status` |
| Restart Laravel queue workers | `php artisan queue:restart` |

## Conclusion

Understanding the difference between Linux threads, independent processes, and long-running Laravel workers is essential for diagnosing server resource problems.

The most important lessons are:

1. Docker daemon threads share memory. Do not multiply their `RES` values.
2. PHP-FPM workers are independent processes and can consume significant memory.
3. Use `/proc/PID/cgroup` to determine whether a process runs on the host or inside Docker.
4. Repeated `schedule:run` processes usually indicate a blocked scheduler invocation or an underlying dependency problem.
5. `withoutOverlapping()` prevents overlapping scheduled tasks, but does not prevent Cron from starting new scheduler processes.
6. Laravel queue workers are designed to run continuously and should be managed by Supervisor or systemd.
7. Configure worker lifecycle limits and database connection timeouts to reduce the impact of long-running processes and temporary infrastructure failures.

When a server experiences unexpected PHP process accumulation, start by identifying the process, checking its runtime, inspecting its parent process and execution environment, and verifying database and Redis connectivity. This approach is much more reliable than immediately killing processes or reducing worker counts.