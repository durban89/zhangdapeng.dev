+++
title = "Running Cron Jobs in Docker with Alpine Linux and Supervisor"
date = 2026-12-15T09:00:00+08:00
lastmod = 2026-12-15T09:00:00+08:00
slug = "docker-alpine-cron-supervisor"
description = "Learn how to configure cron jobs in Alpine-based Docker containers using BusyBox crond and Supervisor, fix bind mount synchronization issues, and troubleshoot crontab execution errors."
categories = ["Development", "Docker", "Linux"]
tags = ["Docker", "Alpine Linux", "Cron", "BusyBox", "Supervisor", "PHP"]

toc = true

image = "cover.png"
image_alt = "Docker Alpine Linux container architecture with PHP CLI, BusyBox Cron, Supervisor, and Laravel scheduled tasks"
+++

## Introduction

When running PHP applications in Docker, scheduled tasks and queue workers often need to run independently from the web application container.

A common approach is to use a dedicated PHP CLI container with Alpine Linux, BusyBox crond, and Supervisor.

This setup provides a lightweight environment for running scheduled tasks while allowing Supervisor to manage multiple background processes.

However, several issues may arise during configuration:

- Changes to a mounted crontab file are not reflected inside the container.
- BusyBox crond reports errors such as `nobody: not found`.
- Cron jobs fail because of incorrect file permissions or command paths.
- Cron processes are not managed correctly by Supervisor.

This article explains these issues and how to configure a reliable cron environment.

## 1. Docker Compose Configuration

Consider the following Docker Compose configuration for a PHP 7.2.34 cron container:

```yaml
php7234-cron-demo:
  image: registry-vpc.cn-hangzhou.aliyuncs.com/space-qn/web-php-7.2.34:1.0.1
  container_name: php7234-cron-demo
  restart: always
  command:
    ["supervisord", "-n", "-c", "/etc/supervisor/supervisord.conf"]
  volumes:
    # Supervisor configuration
    - ./worker/supervisor:/etc/supervisor/conf.d:ro

    # Crontab configuration
    - ./worker/crontabs:/etc/crontabs:ro

    # Worker logs
    - /mnt/worker/logs:/var/log/worker:rw

    # PHP CLI configuration
    - ./worker/php-cli.ini:/usr/local/etc/php/conf.d/99-cli-override.ini:ro

    # Application directory
    - /mnt/www/demo-crontab:/var/www/demo-crontab:ro

    # Writable application directories
    - /mnt/www/demo-crontab/storage:/var/www/demo-crontab/storage:rw
    - /mnt/www/demo-crontab/bootstrap/cache:/var/www/demo-crontab/bootstrap/cache

  networks:
    - web_internal
```

The container uses Supervisor as its main process instead of running crond directly.

Supervisor can manage multiple processes, including:

- Cron daemon (`crond`)
- Laravel queue workers
- Other background services

The `-n` option keeps Supervisor running in the foreground, which is necessary for Docker to manage the container lifecycle correctly.

## 2. Fixing Crontab Bind Mount Synchronization Issues

Initially, the crontab file might be mounted as follows:

```yaml
- ./worker/crontab:/etc/crontabs/root:ro
```

After modifying `./worker/crontab` on the host, the changes may not appear inside the container.

### Why does this happen?

The problem is related to how Docker handles bind mounts of individual files.

Some editors, including Vim, VS Code, and SFTP clients, use atomic file replacement when saving changes.

Instead of modifying the original file directly, the editor may:

1. Create a temporary file.
2. Write the updated content.
3. Rename the temporary file to replace the original file.

This changes the file's inode.

A Docker bind mount of an individual file can continue referencing the original file object, so the container may still see the old content.

### Verify the inode

On the host:

```bash
ls -i ./worker/crontab
```

Inside the container:

```bash
docker exec php7234-cron-demo \
  ls -i /etc/crontabs/root
```

Comparing the inode numbers can help identify whether the container is still referencing the old file.

### Recommended solution: Mount the entire directory

Instead of mounting a single file, mount the whole crontab directory.

First, create the directory structure:

```bash
mkdir -p ./worker/crontabs
mv ./worker/crontab ./worker/crontabs/root
```

Set the appropriate ownership and permissions:

```bash
sudo chown root:root ./worker/crontabs/root
sudo chmod 0600 ./worker/crontabs/root
```

Then update Docker Compose:

```yaml
volumes:
  - ./worker/crontabs:/etc/crontabs:ro
```

With a directory bind mount, replacing a file inside the mounted directory will be visible through the mount.

This avoids the common single-file bind mount inode replacement problem.

After changing the volume configuration, recreate the container:

```bash
docker compose up -d --force-recreate php7234-cron-demo
```

**Note:** If you keep the original single-file mount, restarting the container after replacing the host file can also refresh the mount.

## 3. Alpine Linux Crontab Format

Another common problem is the following error:

```text
/bin/ash: nobody: not found
```

This usually occurs when a crontab entry uses the system-wide cron format, which includes a username field.

### Debian/Ubuntu vs. Alpine Linux

Different cron implementations use different formats.

Debian and Ubuntu commonly use `/etc/crontab`, which supports six fields:

```text
Minute Hour Day Month Weekday User Command
```

Alpine Linux typically uses BusyBox crond with per-user crontab files located in `/etc/crontabs/`.

For example:

```text
/etc/crontabs/root
```

These files use five time fields followed directly by the command:

```text
Minute Hour Day Month Weekday Command
```

BusyBox crond already knows which user owns the crontab file.

Therefore, adding `root` or `nobody` as an extra field causes the shell to interpret it as part of the command.

### Incorrect configuration

```cron
* * * * * nobody php /var/www/demo-crontab/artisan schedule:run
```

BusyBox crond interprets `nobody` as the executable command, resulting in:

```text
/bin/ash: nobody: not found
```

### Correct configuration

If the task should run as root, remove the username:

```cron
* * * * * /usr/local/bin/php /var/www/demo-crontab/artisan schedule:run >> /var/log/worker/cron.log 2>&1
```

This is the recommended approach when the crontab file is `/etc/crontabs/root`.

### Running tasks as another user

If the application needs to run as `nobody`, explicitly switch users in the command:

```cron
* * * * * su -s /bin/sh nobody -c "/usr/local/bin/php /var/www/demo-crontab/artisan schedule:run" >> /var/log/worker/cron.log 2>&1
```

Make sure the target user exists, has the required permissions, and can access the application files.

## 4. Configure Supervisor to Manage Crond

Since the container starts Supervisor as its main process, crond should also be registered as a Supervisor program.

Create a configuration file under `./worker/supervisor/`, for example `crond.ini`:

```ini
[program:crond]
command=/usr/sbin/crond -f -l 2
autostart=true
autorestart=true
priority=10
stdout_logfile=/var/log/worker/crond.log
stderr_logfile=/var/log/worker/crond-error.log
```

The options mean:

- `-f`: Run crond in the foreground.
- `-l 2`: Set the BusyBox crond log level.
- `autostart=true`: Start crond when Supervisor starts.
- `autorestart=true`: Restart crond if it exits unexpectedly.

Verify the crond executable path inside the image:

```bash
docker exec php7234-cron-demo which crond
```

The exact executable path may differ depending on the image.

After updating the Supervisor configuration, restart the container or reload Supervisor.

You can inspect the process status with:

```bash
docker exec php7234-cron-demo supervisorctl status
```

To restart crond:

```bash
docker exec php7234-cron-demo \
  supervisorctl restart crond
```

## 5. Troubleshooting Checklist

If scheduled tasks are not running, check the following items.

### 5.1 Check whether crond is running

```bash
docker exec php7234-cron-demo ps aux | grep crond
```

### 5.2 Check the crontab content

```bash
docker exec php7234-cron-demo cat /etc/crontabs/root
```

### 5.3 Check file permissions

```bash
docker exec php7234-cron-demo \
  ls -l /etc/crontabs/root
```

For Alpine's BusyBox crond, use a root-owned crontab with restrictive permissions, typically `0600`.

### 5.4 Verify the PHP executable

Cron runs with a minimal environment, so using an absolute executable path is recommended.

```bash
docker exec php7234-cron-demo which php
```

### 5.5 Check application permissions

Make sure the user running the scheduled task can access:

- The Laravel application directory.
- The `storage` directory.
- The `bootstrap/cache` directory.
- Any required environment configuration.

### 5.6 Check cron logs

```bash
docker exec php7234-cron-demo \
  tail -f /var/log/worker/cron.log
```

You can also inspect Supervisor logs:

```bash
docker exec php7234-cron-demo \
  supervisorctl tail -f crond
```

Make sure the log directory exists and is writable by the process.

## Conclusion

Running cron jobs in an Alpine-based Docker container requires attention to bind mount behavior, BusyBox crond's configuration format, and process management.

The key points are:

1. Prefer directory bind mounts over individual file mounts for crontab configuration.
2. Use Alpine's five-field per-user crontab format without an additional username.
3. Use absolute executable paths for PHP commands.
4. Configure Supervisor to manage crond and other background processes.
5. Verify file ownership, permissions, and application directory access.

With these configurations, a dedicated PHP CLI container can reliably handle Laravel scheduled tasks and background workers without running cron directly in the web application container.