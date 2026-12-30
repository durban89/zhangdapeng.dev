+++
title = "Fixing PHP Warnings in Laravel Queue Workers Running Under Supervisor"
slug = "fix-php-warnings-laravel-queue-worker-supervisor"
date = 2026-12-31T14:23:00+08:00
lastmod = 2026-12-31T14:23:00+08:00
description = "Troubleshooting PHP extension loading warnings in Laravel 13 queue workers running under Supervisor inside Docker, including PHP configuration, user permissions, and worker process management."
tags = ["Laravel", "PHP 8.5", "Docker", "Supervisor", "Queue Worker", "Troubleshooting"]
categories = ["Laravel"]

toc = true

image = "cover.png"
image_alt = "Fixing PHP Warnings in Laravel Queue Workers Running Under Supervisor with Docker and PHP 8.5"

+++

# Fixing PHP Warnings in Laravel Queue Workers Running Under Supervisor

When running Laravel queue workers through Supervisor inside a Docker container, you may encounter PHP warnings that do not appear when executing the same Artisan command manually.

This can be particularly confusing when multiple Laravel projects share the same Docker container and use the same PHP binary, yet only one project produces warnings.

Recently, I encountered this issue while running Laravel 13 with PHP 8.5. The investigation revealed that the problem was related to the Linux user configured for the Supervisor process.

This article documents the symptoms, investigation process, and final solution.

## 1. The Problem

The queue worker was configured to process jobs from a dedicated queue:

```bash
php /var/www/demo-server/artisan queue:work \
    --queue=user-data-job \
    --sleep=3 \
    --tries=3 \
    --max-time=3600
```

However, Supervisor periodically produced the following output:

```text
Worker STOPPED Maximum run time exceeded

PHP Warning: Failed loading Zend extension 'opcache.so'

PHP Warning: Module "memcached" is already loaded
PHP Warning: Module "mongodb" is already loaded
PHP Warning: Module "zip" is already loaded
PHP Warning: Module "swoole" is already loaded
PHP Warning: Module "imagick" is already loaded
PHP Warning: Module "redis" is already loaded
```

There were two different types of messages here:

- `Worker STOPPED Maximum run time exceeded`: The worker reached its configured maximum execution time.
- PHP extension warnings: PHP could not load the OPcache extension and reported that several extensions had already been loaded.

Interestingly, manually executing the queue worker did not produce these warnings:

```bash
php /var/www/demo-server/artisan queue:work \
    --queue=user-data-job
```

The only output was:

```text
INFO Processing jobs from the [user-data-job] queue.
```

This suggested that the issue was related to the execution environment rather than the Laravel queue implementation itself.

## 2. Comparing Supervisor Configurations

The Docker container was running multiple Laravel projects through Supervisor.

One project worked normally:

```ini
[program:couple-user-register-init-list]
process_name=%(program_name)s_%(process_num)02d

command=/usr/local/bin/php /var/www/demo2-server-2/artisan queue:work --queue=couple-user-register-init-list --sleep=3 --tries=1 --daemon

autostart=true
autorestart=true
user=root
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/demo2-server-2/storage/logs/worker.log
```

The problematic project used the following configuration:

```ini
[program:laravel-worker-user-data]
process_name=%(program_name)s_%(process_num)02d

command=/usr/local/bin/php /var/www/demo-server/artisan queue:work --queue=user-data-job --sleep=3 --tries=3 --max-time=3600

autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=nobody
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/demo-server/storage/logs/worker-user-data.log
stopwaitsecs=3600
```

Initially, the configurations appeared almost identical.

However, there were two important differences:

1. The working project ran as `root`.
2. The problematic project ran as `nobody`.

The problematic worker also used `--max-time=3600`, which caused it to exit after one hour and allowed Supervisor to restart it.

The maximum runtime option was not the cause of the PHP warnings. It simply made the worker restart periodically.

## 3. Investigating PHP Configuration

The next step was to determine whether the two Linux users loaded different PHP configurations.

First, inspect the PHP configuration under the current user:

```bash
/usr/local/bin/php --ini
```

Then execute the same command as `nobody`:

```bash
su -s /bin/sh nobody -c "/usr/local/bin/php --ini"
```

The results were particularly interesting.

### Running as root

```text
Configuration File (php.ini) Path: "/usr/local/lib"

Loaded Configuration File: "/usr/local/lib/php.ini"

Scan for additional .ini files in: (none)

Additional .ini files parsed: (none)
```

No PHP warnings appeared.

### Running as nobody

```text
PHP Warning: Failed loading Zend extension 'opcache.so'

PHP Warning: Module "memcached" is already loaded
PHP Warning: Module "mongodb" is already loaded
PHP Warning: Module "zip" is already loaded
PHP Warning: Module "swoole" is already loaded
PHP Warning: Module "imagick" is already loaded
PHP Warning: Module "redis" is already loaded

Configuration File (php.ini) Path: "/usr/local/lib"

Loaded Configuration File: "/usr/local/lib/php.ini"

Scan for additional .ini files in: (none)

Additional .ini files parsed: (none)
```

This confirmed that the warnings were reproducible simply by running the PHP CLI as `nobody`.

It was no longer necessary to investigate Laravel application code or queue job implementations.

The difference was associated with the execution user.

## 4. Understanding the Role of Supervisor's user Directive

Supervisor provides a `user` directive that determines which operating-system user executes a managed process.

For example:

```ini
user=root
```

Or:

```ini
user=nobody
```

These two configurations do not necessarily produce identical execution environments.

Different users can have different:

- File and directory access permissions.
- Environment variables.
- Access to PHP configuration files.
- Access to application directories and mounted volumes.

In this case, running the PHP CLI as `nobody` consistently reproduced the warnings, while running it as `root` did not.

This established a strong connection between the Supervisor process user and the PHP configuration loading problem.

It is important not to assume that every `already loaded` warning is caused by duplicate configuration files. The actual PHP configuration and execution environment should be inspected before changing extension settings.

## 5. Why Running as root Solved the Problem

The project files inside the Docker container were owned by `root`.

This included the Laravel application directories and files used by the queue worker.

The original Supervisor configuration was:

```ini
user=nobody
```

Changing it to:

```ini
user=root
```

immediately eliminated the PHP warnings.

The updated configuration became:

```ini
[program:laravel-worker-user-data]
process_name=%(program_name)s_%(process_num)02d

command=/usr/local/bin/php /var/www/demo-server/artisan queue:work --queue=user-data-job --sleep=3 --tries=3 --max-time=3600

autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=root
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/demo-server/storage/logs/worker-user-data.log
stopwaitsecs=3600
```

After changing the configuration, reload Supervisor:

```bash
supervisorctl reread
supervisorctl update
```

Then check the worker status:

```bash
supervisorctl status
```

The queue workers can now start without the previous PHP extension warnings.

## 6. Security Considerations

Although changing the process user to `root` solved the immediate problem, running application processes as root is not always the best long-term approach.

There are several considerations.

### Security isolation

Running queue workers as root gives them elevated privileges inside the container.

If a vulnerability exists in the application or job processing logic, the potential impact of an exploit can be greater.

Whenever possible, use a dedicated non-root user with the minimum permissions required.

### File ownership

If the Laravel project directory is mounted from the Docker host, files created by a root process may also be owned by root on the host.

This can cause permission conflicts when other processes or developers attempt to modify those files.

### Shared storage permissions

Laravel queue workers need write access to directories such as:

```text
storage/
bootstrap/cache/
```

If PHP-FPM and queue workers run under different users, make sure they have compatible permissions when accessing shared logs, cache files, and application data.

For a production environment, a dedicated application user with properly configured directory ownership is generally preferable.

## 7. Useful Troubleshooting Commands

The following commands are useful when investigating PHP configuration differences between Supervisor processes and manually executed commands.

**Check the PHP binary:**

```bash
which php

/usr/local/bin/php -v
```

**Inspect the loaded PHP configuration:**

```bash
/usr/local/bin/php --ini
```

**Compare PHP configuration under different users:**

```bash
/usr/local/bin/php --ini

su -s /bin/sh nobody -c "/usr/local/bin/php --ini"
```

**Inspect PHP-related environment variables:**

```bash
env | grep -i php

su -s /bin/sh nobody -c "env | grep -i php"
```

**Check PHP configuration file permissions:**

```bash
ls -la /usr/local/lib/php.ini

ls -la /usr/local/etc/php/

ls -la /usr/local/etc/php/conf.d/
```

**Inspect Laravel directory ownership:**

```bash
ls -ld /var/www/demo-server/storage

ls -ld /var/www/demo-server/bootstrap/cache
```

These checks help distinguish PHP configuration problems from Supervisor execution-user and filesystem permission issues.

## Conclusion

This issue demonstrates why a PHP command that works perfectly in a terminal may behave differently when executed through Supervisor.

Even when two Laravel projects share the same Docker container and PHP binary, their Supervisor configurations can produce different execution environments.

In this particular case:

- Laravel 13 and PHP 8.5 were not the root cause.
- The queue worker's `--max-time=3600` option only controlled its restart cycle.
- The PHP warnings could be reproduced by executing PHP as `nobody`.
- Changing the Supervisor process user from `nobody` to `root` eliminated the warnings.
- The project's files were already owned by root, which also made the root execution configuration consistent with the existing container permissions.

**The key takeaway:** When PHP CLI behaves differently under Supervisor than it does during manual execution, compare the actual execution user and PHP configuration environment before modifying Laravel application code or reinstalling PHP extensions.

A small difference in the Supervisor `user` directive can make a significant difference in how a process behaves inside Docker.
