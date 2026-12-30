+++
title = "Managing Supervisor and Cron Configurations in Docker Compose"
slug = "docker-compose-supervisor-cron-configuration"
date = 2026-12-30T12:37:00+08:00
lastmod = 2026-12-30T12:37:00+08:00
draft = false
description = "Learn how to manage Supervisor and Cron configurations in an Ubuntu-based PHP Docker container using Docker Compose directory mounts and configuration hot reloading."
tags = ["Docker", "Docker Compose", "Supervisor", "Cron", "PHP", "Ubuntu"]
categories = ["Docker"]

toc = true

image = "cover.png"
image_alt = "Managing Supervisor and Cron configurations in Docker Compose with PHP 8.5.12 on Ubuntu 22.04"

+++

# Managing Supervisor and Cron Configurations in Docker Compose

When running PHP applications inside Docker containers, managing process configurations and scheduled tasks can become inconvenient if configuration files are embedded directly in the Docker image.

For example, a PHP container may need to run several services simultaneously:

- PHP-FPM for handling PHP requests.
- Supervisor for managing background processes and workers.
- Cron for executing scheduled tasks.
- Laravel Scheduler for running scheduled application commands.

Instead of modifying configuration files directly inside a running container, a better approach is to manage these configurations on the host and mount them into the container using Docker Compose.

This approach makes configuration changes easier to maintain and allows most updates to take effect without rebuilding the Docker image.

This article demonstrates how to configure these components in an Ubuntu 22.04-based PHP 8.5.12 container.

## 1. Environment Overview

The example uses the following environment:

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 22.04 |
| PHP Version | PHP 8.5.12 |
| Container Runtime | Docker |
| Orchestration | Docker Compose |
| Process Manager | Supervisor |
| Scheduled Tasks | Cron |
| Application Framework | Laravel |

The container is named `php8512-demo3-server`.

Its primary responsibilities are:

1. Running PHP-FPM.
2. Managing application processes through Supervisor.
3. Executing Laravel scheduled tasks through Cron.

## 2. Manage Supervisor Configuration Outside the Container

By default, Supervisor loads configuration files according to the `[include]` section in `supervisord.conf`.

A typical configuration looks like this:

```ini
[include]
files = conf.d/*.ini
```

This pattern only matches `.ini` files directly inside the `conf.d` directory.

For example:

```text
/etc/supervisor/
├── supervisord.conf
└── conf.d/
    ├── worker.ini
    └── queue.ini
```

However, when configurations are organized into subdirectories, the default pattern will not load those files.

Consider this directory structure:

```text
/etc/supervisor/
├── supervisord.conf
└── conf.d/
    ├── worker/
    │   ├── default.ini
    │   └── high-priority.ini
    └── scheduler/
        └── scheduler.ini
```

To support one-level nested directories, update the include configuration:

```ini
[include]
files = conf.d/*.ini conf.d/*/*.ini
```

This configuration supports both:

- `conf.d/*.ini`
- `conf.d/*/*.ini`

**Important:** Supervisor uses Python's glob matching behavior. The `**` pattern should not be assumed to provide recursive matching at arbitrary directory depths. Explicit patterns are more predictable when using Supervisor's default configuration loading behavior.

If deeper directory nesting is required, add the corresponding patterns explicitly.

For example:

```ini
[include]
files = conf.d/*.ini conf.d/*/*.ini conf.d/*/*/*.ini
```

### Complete supervisord.conf

The following is the simplified configuration used in this example:

```ini
[unix_http_server]
file=/var/run/supervisor.sock

[supervisord]
logfile=/usr/local/var/log/supervisord.log
logfile_maxbytes=50MB
logfile_backups=10
loglevel=info
pidfile=/tmp/supervisord.pid
nodaemon=false
silent=false
minfds=1024
minprocs=200

[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///var/run/supervisor.sock

[include]
files = conf.d/*.ini conf.d/*/*.ini
```

The Supervisor log is configured under `/usr/local/var/log/`, which is mounted from the host. This makes it possible to inspect Supervisor logs directly without entering the container.

## 3. Manage Cron Jobs Outside the Container

Another common problem is maintaining Cron tasks inside Docker containers.

Editing the system crontab directly inside a running container is inconvenient because those changes may disappear when the container is recreated.

A better approach is to maintain the Cron configuration on the host and import it during container startup.

### 3.1 Create the Host Directory

Create the following directory structure:

```text
config/
└── demo3-server/
    ├── supervisor/
    │   ├── supervisord.conf
    │   └── conf.d/
    │       ├── worker/
    │       │   └── worker.ini
    │       └── scheduler/
    │           └── scheduler.ini
    └── cron/
        └── root
```

The `root` file contains the Cron jobs that should run inside the container.

### 3.2 Configure the Laravel Scheduler

For a Laravel application, the scheduler can be triggered every minute using:

```cron
* * * * * cd /var/www/demo3-server/ && /usr/local/bin/php artisan schedule:run >> /var/log/cron.log 2>&1
```

This command performs three operations:

1. Runs every minute.
2. Changes the working directory to `/var/www/demo3-server/`.
3. Executes Laravel's `schedule:run` command.

Output and errors are redirected to `/var/log/cron.log`.

The project directory must exist inside the container, and the PHP executable path must match the actual PHP installation.

### 3.3 Import the Crontab During Startup

Ubuntu 22.04 uses the standard Cron implementation.

Instead of directly mounting a host file into `/var/spool/cron/crontabs/root`, mount the configuration directory to a separate location:

```yaml
- "./config/demo3-server/cron:/etc/custom-cron:ro"
```

Then import the configuration using:

```bash
crontab /etc/custom-cron/root
```

This approach has several advantages:

- The host maintains the source configuration.
- The container imports it using the standard `crontab` command.
- The host configuration can be mounted read-only.
- Updating the source file does not require rebuilding the Docker image.

One important detail: updating the host-side file does not automatically update the installed crontab. After changing the file, execute the import command again.

## 4. Final Docker Compose Configuration

With Supervisor and Cron configurations managed externally, the final Docker Compose service becomes much cleaner.

```yaml
php8512-demo3-server:
  environment:
    SSH_AUTH_SOCK: $SSH_AUTH_SOCK
  hostname: php8512-demo3-server
  image: mirror.aliyuncs.com/hlai/web-php-8.5.12:1.0.0
  privileged: true
  networks:
    - lnmp
  ports:
    - "127.0.0.1:53005:53005"
  volumes:
    - "/root/.ssh:/root/.ssh"
    - "/usr/local/openresty/nginx/html/demo3-server:/var/www/demo3-server"
    - "/usr/local/var/log/:/usr/local/var/log/"
    - "./config/demo3-server/supervisor/:/etc/supervisor/:ro"
    - "./config/demo3-server/cron:/etc/custom-cron:ro"
  restart: always
  stdin_open: true
  tty: true
  command:
    - /bin/bash
    - -c
    - |
      crontab /etc/custom-cron/root
      /usr/bin/supervisord -c /etc/supervisor/supervisord.conf
      /usr/local/sbin/php-fpm -y /usr/local/etc/php-fpm.conf -c /usr/local/lib/php.ini
      /usr/sbin/cron -f
```

### Why Mount the Entire Supervisor Directory?

Instead of mounting individual files:

```yaml
- "./config/demo3-server/supervisor/supervisord.conf:/etc/supervisor/supervisord.conf:ro"
- "./config/demo3-server/supervisor/conf.d:/etc/supervisor/conf.d:ro"
```

Mount the entire directory:

```yaml
- "./config/demo3-server/supervisor/:/etc/supervisor/:ro"
```

This provides a simpler configuration and avoids a common Docker bind-mount issue.

When a single file is bind-mounted into a container, editing it with tools such as Vim may replace the underlying file through an atomic rename. The container can continue referencing the old inode and fail to see the updated content.

Mounting the parent directory avoids this particular single-file bind-mount problem. Newly created or replaced files inside the mounted directory can be visible to the container.

The mount is read-only from the container's perspective, while the host remains responsible for managing the configuration files.

**Note:** The host directory must contain the complete Supervisor configuration structure required by the image, including `supervisord.conf` and `conf.d/`.

## 5. Deploy the Updated Configuration

After preparing the host directories and configuration files, recreate the container:

```bash
docker compose up -d --force-recreate php8512-demo3-server
```

This ensures that Docker applies the updated volume mounts and startup command.

### 5.1 Verify Cron Configuration

Check whether the new Cron job has been installed:

```bash
docker exec php8512-demo3-server crontab -l
```

Expected output:

```cron
* * * * * cd /var/www/demo3-server/ && /usr/local/bin/php artisan schedule:run >> /var/log/cron.log 2>&1
```

### 5.2 Verify Supervisor Processes

Check the processes managed by Supervisor:

```bash
docker exec php8512-demo3-server supervisorctl status
```

This command displays the current status of configured Supervisor programs.

### 5.3 Verify Cron Process

Ubuntu uses `cron`, rather than Alpine Linux's `crond`.

Check whether the Cron daemon is running:

```bash
docker exec php8512-demo3-server pgrep -a cron
```

You should see the running Cron process.

## 6. Update Configurations Without Recreating the Container

One of the biggest advantages of this approach is that most configuration changes no longer require rebuilding the Docker image or recreating the container.

### 6.1 Update Supervisor Configuration

After modifying a Supervisor `.ini` file on the host, run:

```bash
docker exec php8512-demo3-server supervisorctl reread
docker exec php8512-demo3-server supervisorctl update
```

These commands:

- `reread`: Detect configuration changes.
- `update`: Apply changes and start, stop, or restart affected programs when necessary.

For changes that affect the main `supervisord.conf`, a Supervisor reload or container restart may still be necessary.

### 6.2 Update Cron Configuration

After modifying:

```text
./config/demo3-server/cron/root
```

Run:

```bash
docker exec php8512-demo3-server crontab /etc/custom-cron/root
```

The new Cron configuration is installed immediately.

There is no need to restart the container.

## 7. Important Considerations

Although this approach simplifies configuration management, several details are worth remembering.

### 7.1 Cron Uses a Minimal Environment

Cron does not automatically inherit all environment variables from an interactive shell.

If your Laravel application depends on environment variables, ensure they are available to the application through its `.env` file or explicitly configure the required environment.

Using an absolute PHP executable path is also recommended:

```bash
/usr/local/bin/php
```

This avoids relying on the shell's `PATH`.

### 7.2 Verify Application Paths

The Cron command uses:

```bash
cd /var/www/demo3-server/
```

Make sure this directory is correctly mounted:

```yaml
- "/usr/local/openresty/nginx/html/demo3-server:/var/www/demo3-server"
```

Otherwise, Laravel's scheduler will fail because the application cannot be found.

### 7.3 Persist Cron Logs

The current Cron command writes logs to:

```text
/var/log/cron.log
```

However, the Docker Compose configuration mounts:

```yaml
- "/usr/local/var/log/:/usr/local/var/log/"
```

These are different directories.

If you want Cron logs to be accessible directly from the host through the existing log mount, change the Cron command to:

```cron
* * * * * cd /var/www/demo3-server/ && /usr/local/bin/php artisan schedule:run >> /usr/local/var/log/cron.log 2>&1
```

Now both Supervisor and Cron logs can be stored under the mounted log directory.

### 7.4 Container Process Management

The example retains the existing startup strategy, where Supervisor and PHP-FPM are started before Cron runs in the foreground.

For production environments, consider using `exec` for the final foreground process or a dedicated process manager that handles signals and child processes more explicitly.

Also consider separating PHP-FPM, background workers, and Cron into independent containers as the application grows.

## Conclusion

Managing Supervisor and Cron configurations outside Docker images makes PHP containers easier to maintain and update.

The key improvements in this setup are:

1. **External Supervisor configuration:** Keep process configurations on the host and mount the entire configuration directory into the container.
2. **Flexible configuration loading:** Use explicit glob patterns to support Supervisor configuration files in nested directories.
3. **External Cron configuration:** Maintain Cron jobs on the host and import them through the standard `crontab` command.
4. **Simplified deployment:** Recreate the container only when necessary instead of rebuilding the image for every configuration change.
5. **Hot configuration updates:** Use `supervisorctl update` and `crontab` to apply configuration changes without recreating the container.

This approach provides a practical way to manage PHP-FPM, Supervisor, and Cron within an Ubuntu-based Docker environment while keeping application and infrastructure configurations separate.

It also makes the container easier to maintain as the number of background workers and scheduled tasks increases.
