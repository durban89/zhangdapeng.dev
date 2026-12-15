+++
title = "Running Cron and Supervisor in Docker Compose with PHP Alpine"
slug = "docker-compose-cron-supervisor-php-alpine"
date = "2026-12-14T14:00:00+08:00"
lastmod = "2026-12-14T14:00:00+08:00"
description = "Learn how to run Alpine Cron and Supervisor in a dedicated Docker Compose worker container, manage Laravel scheduled tasks and queues, and update configurations without restarting PHP-FPM."
tags = ["Docker", "Docker Compose", "PHP", "Alpine Linux", "Supervisor", "Cron", "Laravel"]
categories = ["Development"]

toc = true

image = "cover.png"
image_alt = "Docker Compose architecture with PHP Alpine containers, Supervisor process management, Cron scheduled tasks, and Laravel queue workers."
+++

# Running Cron and Supervisor in Docker Compose with PHP Alpine

When running multiple Laravel applications with Docker Compose, scheduled tasks and background queue workers need to be managed independently from PHP-FPM.

A practical solution is to create a dedicated Worker container using the same PHP image as the Web container, then use Supervisor to manage both Cron and Laravel queue processes.

This approach provides several benefits:

- Cron and queue workers run independently of PHP-FPM.
- Multiple projects can share the same Worker container.
- Each project can maintain its own Supervisor configuration.
- Cron and queue configurations can be updated without restarting the Web container.
- PHP CLI settings can be separated from PHP-FPM settings.

This article explains the complete setup using an existing PHP 7.2.34 Alpine image.

## 1. Create a Dedicated Worker Container

Assume the existing Docker Compose configuration contains a PHP-FPM service:

```yaml
php7234-web-demo:
  image: registry-vpc.cn-hangzhou.aliyuncs.com/space-qn/web-php-7.2.34:1.0.1
  container_name: php7234-web-demo
  restart: always
  ulimits:
    nofile:
      soft: 65535
      hard: 65535
  volumes:
    - /mnt/www/www.demo.com:/var/www/www.demo.com:ro
    - /mnt/www/www.demo.com/storage:/var/www/www.demo.com/storage:rw
    - /mnt/www/www.demo.com/bootstrap/cache:/var/www/www.demo.com/bootstrap/cache:rw
  networks:
    - web_internal
```

Instead of running Cron and queue workers inside this container, create a separate Worker service using the same image.

```yaml
php7234-cron-demo:
  image: registry-vpc.cn-hangzhou.aliyuncs.com/space-qn/web-php-7.2.34:1.0.1
  container_name: php7234-cron-demo
  restart: always

  ulimits:
    nofile:
      soft: 65535
      hard: 65535

  command: ["supervisord", "-n", "-c", "/etc/supervisor/supervisord.conf"]

  volumes:
    - ./worker/supervisor:/etc/supervisor/conf.d:ro
    - ./worker/crontab:/etc/crontabs/root:ro
    - ./worker/logs:/var/log/worker:rw

    # PHP CLI configuration
    - ./worker/php-cli.ini:/usr/local/etc/php/php-cli.ini:ro

    # Project directories
    - /mnt/www/demo-crontab:/var/www/demo-crontab:ro
    - /mnt/www/demo-crontab/storage:/var/www/demo-crontab/storage:rw
    - /mnt/www/demo-crontab/bootstrap/cache:/var/www/demo-crontab/bootstrap/cache:rw

  networks:
    - web_internal
```

The important part is the startup command:

```bash
supervisord -n -c /etc/supervisor/supervisord.conf
```

The `-n` option keeps Supervisor running in the foreground, allowing it to become the container's main process.

The Web and Worker containers share the same image but have independent processes and filesystems.

Starting or updating the Worker container does not require restarting PHP-FPM.

## 2. Reuse the Existing Alpine Cron Installation

The existing PHP image is based on:

```dockerfile
FROM php:7.2.34-fpm-alpine3.12
```

Its Dockerfile already contains:

```dockerfile
COPY crontab /etc/crontabs/root

RUN chmod 0600 /etc/crontabs/root \
    && touch /var/log/cron.log
```

This indicates that the image is designed to use Alpine's BusyBox Cron.

On Alpine Linux, the Cron daemon is called `crond`, not `cron`.

You can verify its availability with:

```bash
which crond
```

Or:

```bash
ls -l /usr/sbin/crond
```

There is no need to install another Cron package if the existing binary is available.

## 3. Let Supervisor Manage Cron

Create the following directory structure:

```text
worker/
├── crontab
├── php-cli.ini
├── logs/
└── supervisor/
    └── crond.ini
```

Create `worker/supervisor/crond.ini`:

```ini
[program:crond]
command=/usr/sbin/crond -d 8
autostart=true
autorestart=true
user=root
redirect_stderr=true
stdout_logfile=/var/log/worker/crond.log
stdout_logfile_maxbytes=10MB
stdout_logfile_backups=5
```

The important options are:

- `-d 8`: Enables Cron debugging output.
- `autostart=true`: Starts Cron automatically.
- `autorestart=true`: Restarts Cron if it exits unexpectedly.
- `user=root`: Runs the Cron daemon as root.
- `redirect_stderr=true`: Combines standard output and errors into one log file.

You do not need separate `stdout_logfile` and `stderr_logfile` settings.

## 4. Configure the Crontab File

Alpine uses a different crontab format from Debian and Ubuntu.

For `/etc/crontabs/root`, do not specify a username.

For example, `worker/crontab`:

```cron
* * * * * su -s /bin/sh nobody -c "/usr/local/bin/php /var/www/demo-crontab/artisan schedule:run" >> /var/log/worker/cron.log 2>&1
```

This configuration runs Laravel's scheduler every minute.

The `su` command switches execution from root to `nobody`.

This is useful when Laravel queue workers also run under `nobody`, because it helps maintain consistent file ownership in the application's storage directory.

Set the crontab permissions on the host:

```bash
sudo chown root:root /mnt/worker/crontab
sudo chmod 600 /mnt/worker/crontab
```

Verify the mounted file inside the container:

```bash
docker exec php7234-cron-demo ls -l /etc/crontabs/root
```

The expected permissions are:

```text
-rw------- 1 root root
```

The actual bind-mounted file ownership must be checked inside the container, not just on the host.

## 5. Keep Supervisor Configurations Inside Each Project

In a multi-project environment, each project may have its own Supervisor configuration.

For example:

```text
demo-crontab/
├── artisan
├── app/
├── storage/
└── supervisor/
    └── queue.ini

ikoudai/
├── artisan
├── app/
├── storage/
└── supervisor/
    └── worker.ini
```

Instead of copying these files into a central directory, use symbolic links.

The image already has the following Supervisor include configuration:

```ini
[include]
files = conf.d/*.ini
```

Therefore, there is no need to modify the main Supervisor configuration.

On the host, create symbolic links:

```bash
ln -s /var/www/demo-crontab/supervisor/queue.ini \
  ./worker/supervisor/demo-queue.ini
```

Another project can be linked in the same way:

```bash
ln -s /var/www/ikoudai/supervisor/worker.ini \
  ./worker/supervisor/ikoudai-worker.ini
```

**An important detail about symbolic links:**

The source path should be the absolute path inside the container, not the host path.

For example:

```bash
ln -s /var/www/demo-crontab/supervisor/queue.ini \
  ./worker/supervisor/demo-queue.ini
```

This works because the project directory is mounted into the container at `/var/www/demo-crontab`.

The host may display the link as broken because `/var/www` does not exist on the host. That is expected as long as the target exists inside the container.

The symbolic link filename must end in `.ini` because Supervisor only scans files matching `conf.d/*.ini`.

You can verify the link from inside the container:

```bash
docker exec php7234-cron-demo \
  cat /etc/supervisor/conf.d/demo-queue.ini
```

If the configuration content is displayed, the link is accessible.

## 6. Configure Laravel Queue Workers

Each project's Supervisor configuration can remain inside its own repository.

For example:

`supervisor/queue.ini`:

```ini
[program:demo_default]
process_name=%(program_name)s_%(process_num)02d
command=/usr/local/bin/php /var/www/demo-crontab/artisan queue:work --sleep=3 --tries=3 --daemon
autostart=true
autorestart=true
user=nobody
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/demo-crontab/storage/logs/worker.log
```

Important considerations:

- Use the container's project path rather than the host path.
- Keep `storage` writable.
- Set the process user according to the actual directory permissions.
- Use `numprocs` to control the number of worker processes.
- Keep queue logs inside the project's storage directory.

There is no need to modify Laravel application source code simply because the application is moving into a Worker container.

Only the runtime paths and container mounts need to match.

## 7. Separate PHP CLI Configuration from PHP-FPM

The original PHP image disables several functions:

```ini
disable_functions = exec,passthru,shell_exec,system,popen,pcntl_exec
```

These restrictions may interfere with background tasks that depend on process execution.

Create a separate `worker/php-cli.ini`:

```ini
disable_functions =
```

Mount it to:

```yaml
- ./worker/php-cli.ini:/usr/local/etc/php/php-cli.ini:ro
```

This uses PHP's SAPI-specific configuration mechanism to separate CLI settings from PHP-FPM settings.

The original Web container does not mount this file, so its security configuration remains unchanged.

Verify the effective CLI configuration:

```bash
docker exec php7234-cron-demo php -i | grep disable_functions
```

Also check the FPM configuration independently if you need to verify the Web-side restrictions.

## 8. Apply Configuration Changes Without Restarting Web

One of the main advantages of this architecture is that different processes can be updated independently.

### Update Cron configuration

After modifying `worker/crontab`, restart only the Cron process:

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf restart crond
```

### Add or modify Supervisor configuration

After adding a new symbolic link or changing a project `.ini` file:

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf reread

docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf update
```

`reread` scans the configuration directory.

`update` applies the detected changes and starts or stops the corresponding process groups.

### Restart an individual queue

If only a specific queue needs restarting:

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf restart demo_default:*
```

### Update the Worker container configuration

If the Docker Compose configuration itself changes, such as volumes or ulimits:

```bash
docker compose up -d --no-deps php7234-cron-demo
```

This reapplies the Worker service configuration without restarting the Web service.

## 9. Troubleshooting Common Problems

### 9.1 Supervisor reports too many open files

You may encounter:

```text
spawnerr: too many open files to spawn
```

This usually indicates that the Worker container has insufficient file descriptor limits.

If the application runs dozens or hundreds of queue processes, the default limit may be insufficient.

Add the following to the Worker service:

```yaml
ulimits:
  nofile:
    soft: 65535
    hard: 65535
```

Then recreate the Worker container:

```bash
docker compose up -d --no-deps php7234-cron-demo
```

Also monitor memory consumption when running a large number of PHP workers:

```bash
docker stats php7234-cron-demo
```

### 9.2 Supervisor reports EROFS

An error such as:

```text
unknown error making dispatchers: EROFS
```

indicates that Supervisor cannot write to a read-only filesystem.

A common cause is mounting the entire project as read-only:

```yaml
- /mnt/www/demo-crontab:/var/www/demo-crontab:ro
```

But forgetting to mount its writable directories separately.

Add:

```yaml
- /mnt/www/demo-crontab/storage:/var/www/demo-crontab/storage:rw
- /mnt/www/demo-crontab/bootstrap/cache:/var/www/demo-crontab/bootstrap/cache:rw
```

This preserves read-only application code while allowing Laravel to write logs, cache files, and runtime data.

### 9.3 Supervisor reports FATAL

When a queue process enters `FATAL`, check its status:

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf status
```

Check the process log:

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf tail demo_default
```

Common causes include:

- Incorrect Artisan paths.
- Missing project mounts.
- Insufficient storage permissions.
- Database or Redis connectivity problems.
- PHP CLI configuration problems.

You can also run the queue command manually inside the container to see the actual PHP error.

### 9.4 Crontab does not execute

First, verify the crontab file:

```bash
docker exec php7234-cron-demo cat /etc/crontabs/root

docker exec php7234-cron-demo ls -l /etc/crontabs/root
```

Check that:

- The file is not empty.
- It uses Alpine's five-field schedule format without a username.
- The file belongs to root.
- Its permissions are `0600`.
- The file uses LF line endings.
- The Cron process has been restarted after configuration changes.

Remember that Cron daemon logs and task execution logs are different.

If the crontab redirects task output to:

```bash
>> /var/log/worker/cron.log 2>&1
```

You should inspect that file rather than expecting application output in the Supervisor Cron log.

### 9.5 Supervisor socket cannot be found

If this command fails:

```bash
supervisorctl status
```

with:

```text
unix:///run/supervisord.sock no such file
```

your Supervisor configuration may use a different Unix socket path.

In this setup, the Dockerfile configures:

```text
/var/run/supervisor.sock
```

Use the same configuration file when invoking `supervisorctl`:

```bash
supervisorctl -c /etc/supervisor/supervisord.conf status
```

Use this option consistently for `reread`, `update`, and `restart`.

## 10. Managing File Permissions for nobody

Running Laravel queue workers as `nobody` is a reasonable approach when the application directories have matching ownership.

For Alpine Linux, the typical `nobody` UID and GID are:

```text
65534:65534
```

You can assign ownership on the host:

```bash
sudo chown -R 65534:65534 /mnt/www/demo-crontab/storage/
sudo chmod -R 775 /mnt/www/demo-crontab/storage/
```

If `bootstrap/cache` is also writable by the application, configure it accordingly:

```bash
sudo chown -R 65534:65534 /mnt/www/demo-crontab/bootstrap/cache/
sudo chmod -R 775 /mnt/www/demo-crontab/bootstrap/cache/
```

This allows the `nobody` process to create and modify files without running every application process as root.

Avoid using `chmod 777` as a general solution. Match directory ownership and group permissions to the actual process users instead.

For consistency, consider running Laravel scheduled commands as `nobody` too:

```cron
* * * * * su -s /bin/sh nobody -c "/usr/local/bin/php /var/www/demo-crontab/artisan schedule:run" >> /var/log/worker/cron.log 2>&1
```

The Cron daemon itself can remain root so it can read `/etc/crontabs/root`.

## 11. Understanding Laravel Schedule Lock Files

When Laravel runs background scheduled commands, you may see files such as:

```text
storage/framework/schedule-74fd8268da95148d28552dcea52bfb9cc3c1f6e9
```

These files are related to Laravel's scheduled task execution and background process management.

For example, a background task may produce output similar to:

```text
Running scheduled command:
(touch /var/www/demo-crontab/storage/framework/schedule-xxx;
'/usr/local/bin/php' 'artisan' activity:kdhz-update-alipay-order;
rm /var/www/demo-crontab/storage/framework/schedule-xxx) > '/dev/null' 2>&1 &
```

The sequence is:

1. Laravel creates a temporary marker file.
2. It starts the scheduled command in the background.
3. The command executes independently.
4. Laravel removes the marker file after execution finishes.

Therefore, a recently created `schedule-xxx` file does not automatically indicate a problem.

You should investigate only if the file remains for an unusually long time.

Check whether the corresponding Artisan process is still running:

```bash
ps aux | grep artisan
```

Also remember that files created by root-owned scheduled tasks will belong to root, even if your queue workers run as `nobody`.

This is why using a consistent execution user helps avoid storage permission conflicts.

## Conclusion

Using a dedicated Docker Compose Worker container is an effective way to manage Laravel scheduled tasks and background queues.

The recommended architecture is:

- PHP-FPM runs in the Web container.
- Supervisor runs as the main process in the Worker container.
- Alpine `crond` is managed by Supervisor.
- Laravel queue workers are managed by Supervisor.
- Each project maintains its own Supervisor configuration.
- Host-side symbolic links aggregate project configurations into Supervisor's include directory.
- Application code remains read-only, while `storage` and `bootstrap/cache` are writable.
- PHP CLI settings are separated from PHP-FPM settings.

Most importantly, Cron and queue processes can be updated independently without restarting the Web container.

This makes multi-project Laravel deployments easier to maintain, debug, and operate.