+++
title = "Managing Laravel Queue Workers with Supervisor"
slug = "laravel-queue-workers-supervisor-configuration"
date = 2026-12-23T10:00:00+08:00
lastmod = 2026-12-23T10:00:00+08:00
description = "Learn how to manage Laravel queues with Supervisor, consume custom queues, configure multiple workers in a single configuration file, and version-control deployment configurations with Git."
tags = ["Laravel", "PHP", "Queue", "Supervisor", "DevOps"]
categories = ["Development"]
keywords = ["Laravel Queue Worker", "Laravel Supervisor Configuration", "Laravel onQueue", "Laravel Queue Management"]
draft = false

toc = true

image = "cover.png"
image_alt = "Laravel Queue Workers with Supervisor, illustrating custom queues, multiple worker processes, process management, and Git deployment."

+++

# Managing Laravel Queue Workers with Supervisor

Laravel provides a powerful queue system for handling background jobs asynchronously. When an application dispatches jobs to different queues using `onQueue()`, those jobs need corresponding queue workers to consume and execute them.

For production environments, Supervisor is one of the most reliable ways to manage Laravel queue workers. It keeps worker processes running, automatically restarts them when they fail, and allows multiple workers to process different queues independently.

This article explains how to dispatch jobs to custom queues, configure queue workers, compare Cron-based execution with Supervisor, and keep Supervisor configurations inside your Laravel project for easier deployment and version control.

## 1. Dispatch Jobs to a Custom Queue

Laravel allows you to assign a job to a specific queue using the `onQueue()` method.

For example, consider the following code:

```php
dispatch(
    (new UserDataJob(
        $userId,
        json_encode($params),
        'register'
    ))->onQueue('user-data-job')
);
```

This code dispatches a `UserDataJob` instance to the `user-data-job` queue.

It is important to understand that dispatching a job and executing a job are two different operations.

- **Dispatch:** Places the job into the configured queue backend, such as Redis or a database.
- **Consume:** A queue worker retrieves the job and executes its `handle()` method.

Calling `dispatch()` does not mean the job will be executed immediately. A worker must be running and listening to the corresponding queue.

## 2. Run a Worker for a Custom Queue

To consume jobs from the `user-data-job` queue, execute:

```bash
php artisan queue:work --queue=user-data-job
```

If you do not specify a queue name, Laravel normally listens to the default queue.

You can also listen to multiple queues:

```bash
php artisan queue:work --queue=user-data-job,default
```

Laravel processes queues in the specified priority order. Jobs in the first queue are checked before jobs in subsequent queues.

This approach works well for local development and testing, but manually running a worker is not suitable for production environments because the process needs to remain active.

## 3. Using Laravel Task Scheduling to Consume Queues

If you cannot install or configure Supervisor, you can use Laravel's task scheduler to periodically start a queue worker.

For Laravel 11 and later, scheduled tasks are commonly defined in `routes/console.php`.

Add the following configuration:

```php
<?php

use Illuminate\Foundation\Inspiring;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Schedule;
 
Artisan::command('inspire', function () {
    $this->comment(Inspiring::quote());
})->purpose('Display an inspiring quote');

Schedule::command(
    'queue:work --queue=user-data-job --stop-when-empty'
)
    ->everyMinute()
    ->withoutOverlapping();
```

### Understanding the Configuration

- `queue:work`: Starts a Laravel queue worker.
- `--queue=user-data-job`: Only consumes jobs from the specified queue.
- `--stop-when-empty`: Exits after the queue becomes empty.
- `everyMinute()`: Runs the scheduled command once every minute.
- `withoutOverlapping()`: Prevents another scheduled execution while the previous one is still running.

The server must also have Laravel's scheduler configured through system Cron:

```bash
* * * * * cd /var/www/your-project && php artisan schedule:run >> /dev/null 2>&1
```

You can verify the scheduled task with:

```bash
php artisan schedule:list
```

And manually trigger the scheduler:

```bash
php artisan schedule:run -v
```

This approach is relatively simple and does not require an additional process manager.

However, it has some limitations:

- Jobs may wait up to one minute before processing starts.
- Laravel must be bootstrapped repeatedly.
- Worker processes are not continuously available.
- Recovery after an unexpected failure depends on the next scheduled execution.

For production applications that require timely background processing, Supervisor is generally a better choice.

## 4. Cron vs. Supervisor

Both Cron and Supervisor can be used to execute Laravel queue workers, but they serve different purposes.

| Comparison         | Cron                                   | Supervisor                         |
| ------------------ | -------------------------------------- | ---------------------------------- |
| Execution model    | Periodic execution                     | Persistent processes               |
| Processing latency | Up to one minute                       | Processes jobs continuously        |
| Process management | Limited                                | Automatic process monitoring       |
| Failure recovery   | Waits for next execution               | Automatically restarts workers     |
| Concurrency        | Usually limited by scheduled execution | Supports multiple worker processes |
| Resource overhead  | Repeated Laravel initialization        | Long-running processes             |
| Configuration      | Relatively simple                      | Requires Supervisor configuration  |

### When Should You Use Cron?

Cron can be appropriate when:

- The server does not provide permission to install Supervisor.
- Queue traffic is very low.
- Background jobs can tolerate some processing delay.
- You want a simple solution without additional process management.

### When Should You Use Supervisor?

Supervisor is recommended when:

- Jobs should be processed as soon as possible.
- The application has multiple queues.
- Background tasks are important to business operations.
- Workers need automatic recovery after unexpected termination.
- You need multiple workers to process jobs concurrently.

For most production Laravel applications, Supervisor is the preferred solution.

## 5. Configure Supervisor for Laravel Queue Workers

A typical Supervisor configuration for a Laravel worker looks like this:

```ini
[program:laravel-user-data-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/your-project/artisan queue:work --queue=user-data-job --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/your-project/storage/logs/worker-user-data.log
stopwaitsecs=3600
```

### Important Configuration Options

**process_name**

Defines the process name. The process number ensures that multiple worker instances have unique names.

**command**

Specifies the Laravel Artisan command used to start the queue worker.

**autostart**

Automatically starts the worker when Supervisor starts.

**autorestart**

Automatically restarts the worker when its process exits unexpectedly.

**stopasgroup and killasgroup**

Ensure that the process group is stopped together.

**user**

Specifies the operating system user that runs the worker. It should have the necessary permissions to access the Laravel project and its storage directories.

**numprocs**

Defines the number of worker processes.

For example:

```ini
numprocs=2
```

Starts two independent workers.

**--sleep=3**

Waits three seconds before checking the queue again when no jobs are available.

**--tries=3**

Attempts to process a job up to three times before considering it failed.

**--max-time=3600**

Allows the worker to run for up to one hour before exiting. Supervisor can then start a replacement process.

**stdout_logfile**

Specifies where worker output is written.

**stopwaitsecs**

Defines how long Supervisor waits for a process to stop gracefully.

## 6. Keep Supervisor Configuration Inside the Laravel Project

A common deployment problem is that Supervisor configurations are stored directly in system directories such as:

```text
/etc/supervisor/conf.d/
```

This means the configuration is separate from the Laravel application.

If you modify worker settings, add a new queue, or change the number of processes, you must remember to update the server configuration manually.

A better approach is to store the configuration inside the project repository and use a symbolic link to connect it to Supervisor.

### 6.1 Create a Deployment Configuration Directory

Create the following directory structure in your Laravel project:

```text
your-project/
├── app/
├── bootstrap/
├── config/
├── deploy/
│   └── supervisor/
│       └── laravel-workers.conf
├── routes/
├── storage/
├── artisan
└── composer.json
```

The `deploy/supervisor/` directory stores Supervisor configurations that belong to the application.

Because these files are part of the project, they can be committed to Git and maintained alongside application code.

### 6.2 Configure Multiple Queues in One File

Supervisor supports multiple `[program:...]` sections in a single configuration file.

For example, suppose your application has two queues:

- `user-data-job`: Handles user-related background tasks.
- `default`: Handles general background jobs.

You can define both workers in `deploy/supervisor/laravel-workers.conf`:

```ini
; ==========================================
; User Data Queue Worker
; ==========================================

[program:laravel-worker-user-data]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/your-project/artisan queue:work --queue=user-data-job --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/your-project/storage/logs/worker-user-data.log
stopwaitsecs=3600


; ==========================================
; Default Queue Worker
; ==========================================

[program:laravel-worker-default]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/your-project/artisan queue:work --queue=default --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/your-project/storage/logs/worker-default.log
stopwaitsecs=3600


; ==========================================
; Group All Laravel Queue Workers
; ==========================================

[group:laravel-workers]
programs=laravel-worker-user-data,laravel-worker-default
```

This configuration provides several advantages:

1. All queue worker configurations are maintained in one file.
2. Different queues can have independent process counts.
3. Each queue has its own log file.
4. Workers can be managed independently.
5. All workers can be controlled through a single Supervisor group.

For example, the user data queue has two workers, while the default queue has one.

This allows important queues to receive more processing resources without affecting other background tasks.

### 6.3 Configure a Symbolic Link

After deploying the Laravel project to the server, create a symbolic link from the project configuration to Supervisor's system configuration directory.

For Ubuntu or Debian:

```bash
sudo ln -s \
    /var/www/your-project/deploy/supervisor/laravel-workers.conf \
    /etc/supervisor/conf.d/laravel-workers.conf
```

For CentOS or RHEL, the configuration directory is commonly:

```bash
/etc/supervisord.d/
```

The actual directory and file extension should match your Supervisor installation and its include configuration.

Once the symbolic link is created, Supervisor can read the configuration directly from the project repository.

### 6.4 Reload Supervisor Configuration

After creating the symbolic link, execute:

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

Check the worker status:

```bash
sudo supervisorctl status
```

You should see the configured worker processes running.

To restart all Laravel workers in the group:

```bash
sudo supervisorctl restart laravel-workers:*
```

You can also manage an individual worker:

```bash
sudo supervisorctl restart laravel-worker-user-data:*
```

## 7. Integrate Supervisor with the Deployment Process

Once the Supervisor configuration is stored in Git, deployment becomes easier to maintain.

For example, a deployment script can contain:

```bash
#!/bin/bash

set -e

# Pull the latest application code
git pull origin main

# Refresh Supervisor configuration
sudo supervisorctl reread
sudo supervisorctl update

# Restart Laravel queue workers
php artisan queue:restart
```

There are two important operations here.

**Supervisor configuration reload**

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

These commands detect and apply changes to Supervisor configuration files.

**Laravel queue worker restart**

```bash
php artisan queue:restart
```

Laravel queue workers are long-running processes. They do not automatically reload modified PHP application code.

The `queue:restart` command signals workers to exit gracefully after their current job finishes. Supervisor then starts replacement processes because `autorestart=true` is configured.

This ensures that newly deployed application code is loaded by the workers.

### Handling Different Server Environments

Different environments may have different project paths and operating system users.

For example:

- Development: `/home/developer/project`
- Production: `/var/www/your-project`
- Ubuntu worker user: `www-data`
- CentOS worker user: `nginx`

In this situation, you can commit a template file:

```text
deploy/supervisor/laravel-workers.conf.example
```

Use placeholders for environment-specific values.

Then keep the actual server-specific configuration outside Git by adding it to `.gitignore`.

This allows the project to maintain a shared configuration template without forcing every server to use identical paths or permissions.

## 8. Use One Worker for Multiple Queues or Separate Workers?

Supervisor also allows a single program to listen to multiple queues:

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/your-project/artisan queue:work --queue=user-data-job,default --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/your-project/storage/logs/worker.log
stopwaitsecs=3600
```

This is simpler when the application only has a few lightweight queues.

However, separate worker programs are generally more flexible.

For example, if the default queue contains several time-consuming jobs, those jobs may delay the processing of other queues when workers share the same queue priority configuration.

With separate programs, each queue has its own workers and process allocation.

For applications with different job priorities or processing requirements, separate worker programs are usually easier to manage.

## 9. Final Recommendations

For production Laravel applications, I recommend the following approach:

1. Use `onQueue()` to assign jobs to specific queues.
2. Use Supervisor to manage long-running queue workers.
3. Keep all queue worker definitions in one project-level configuration file.
4. Use separate `[program:...]` sections for queues with different processing requirements.
5. Use a Supervisor group to manage all workers together.
6. Store the configuration in Git and connect it to Supervisor using a symbolic link.
7. Include Supervisor configuration reloads and Laravel worker restarts in your deployment process.

The most important distinction is that **dispatching a job, scheduling a job, and consuming a job are three different operations**.

If your application already dispatches jobs using `onQueue()`, you do not need to dispatch them again through Laravel's scheduler. You only need to ensure that a queue worker is listening to the correct queue.

By keeping Supervisor configurations alongside your Laravel application, you can make queue management more consistent, maintainable, and deployment-friendly.
