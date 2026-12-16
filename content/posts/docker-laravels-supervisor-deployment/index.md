+++
title = "Running LaravelS with Supervisor in Docker: Deployment and Troubleshooting"
slug = "docker-laravels-supervisor-deployment"
date = 2026-12-16T14:30:00+08:00
lastmod = 2026-12-16T14:30:00+08:00
description = "A practical guide to running LaravelS with Swoole and Supervisor in Docker, covering Nginx networking, process management, permissions, port conflicts, and graceful reloads."
categories = ["Development", "Docker", "Laravel", "PHP"]
tags = ["Docker", "Docker Compose", "LaravelS", "Swoole", "Supervisor", "Nginx", "PHP"]
draft = false

toc = true

image = "cover.png"
image_alt = "Docker LaravelS deployment with Supervisor, Nginx, Swoole, container networking, and process management."
+++

# Running LaravelS with Supervisor in Docker: Deployment and Troubleshooting

## Introduction

Running Laravel applications with LaravelS and Swoole requires more than simply starting the server. In a Docker environment, process management, container networking, filesystem permissions, and graceful shutdowns are equally important.

In this deployment, Nginx acts as the reverse proxy, while LaravelS runs inside a PHP container. Supervisor manages the LaravelS process to provide automatic startup and recovery.

During the deployment, several issues were encountered:

- Nginx returned `Connection refused` even though LaravelS had been started.
- Swoole reported unsupported configuration options.
- LaravelS could not write PID files and runtime logs.
- Port `5202` was already in use.
- Supervisor reported `ERROR (spawn error)` during restarts.
- It was unclear whether Supervisor was still necessary when LaravelS provided its own `reload` command.

This guide organizes the troubleshooting process into a practical deployment reference.

## 1. Understanding the Docker Architecture

The deployment uses separate containers for different responsibilities:

| Container | Responsibility |
|---|---|
| Nginx | HTTP and HTTPS reverse proxy |
| `php7234-web-demo` | PHP web environment |
| `php7234-cron-demo` | Cron jobs and LaravelS process |

LaravelS listens on port `5202` inside the Docker container.

The containers communicate over an internal Docker network. There is no requirement to expose port `5202` publicly.

The request flow is:

```text
Client
  |
  v
Nginx
  |
  | Docker internal network
  v
php7234-cron-demo:5202
  |
  v
LaravelS / Swoole
  |
  v
Laravel Application
```

The most important rule is that Nginx must connect to the container where LaravelS is actually running.

## 2. Fixing the Nginx Upstream Configuration

The original Nginx upstream configuration was:

```nginx
upstream laravels_demo {
    server php7234-web-demo:5202 weight=5 max_fails=3 fail_timeout=30s;
    keepalive 16;
}
```

However, LaravelS was ultimately configured to run inside `php7234-cron-demo`, not `php7234-web-demo`.

As a result, Nginx attempted to connect to a container that did not have LaravelS listening on port `5202`.

The error looked like this:

```text
connect() failed (111: Connection refused) while connecting to upstream
upstream: "http://172.18.0.3:5202/..."
```

Update the upstream to point to the correct container:

```nginx
upstream laravels_demo {
    server php7234-cron-demo:5202 weight=5 max_fails=3 fail_timeout=30s;
    keepalive 16;
}
```

Validate and reload Nginx:

```bash
sudo nginx -t
sudo nginx -s reload
```

There is no need to publish port `5202` to the host or expose it to the public Internet. Communication over the internal Docker network is sufficient.

**Tip:** Use Docker service names or container names instead of hardcoded container IP addresses. Container IP addresses can change when containers are recreated.

## 3. Starting LaravelS and Handling Swoole Warnings

The initial manual startup command was:

```bash
sudo docker run --rm -it \
  -v /mnt/www/m.demo.cc:/var/www/m.demo.cc \
  -w /var/www/m.demo.cc \
  -u $(id -u deploy-user):$(id -g deploy-user) \
  registry-vpc.cn-hangzhou.aliyuncs.com/demo/web-php-7.2.34:1.0.1 \
  php -d disable_functions="" artisan laravels start
```

The runtime environment reported:

```text
PHP: 7.2.34
Swoole: 4.8.13
Laravel Framework: 5.2.45
```

LaravelS eventually printed:

```text
LaravelS: PID[12] is running at 0.0.0.0:5202.
```

This indicates that the server successfully started and began listening on port `5202`.

However, several warnings were also displayed:

```text
unsupported option [request_slowlog_timeout]
unsupported option [request_slowlog_file]
unsupported option [trace_event_worker]
```

These warnings indicate that the installed Swoole version does not recognize those configuration options.

Check the `swoole` section in `config/laravels.php` and remove or comment out settings that are no longer supported:

```php
'swoole' => [
    // Other configuration options...

    // 'request_slowlog_timeout' => 2,
    // 'request_slowlog_file' => storage_path('logs/slow.log'),
    // 'trace_event_worker' => true,
],
```

These warnings do not necessarily prevent LaravelS from starting, but removing obsolete configuration makes the logs easier to maintain.

## 4. Why Use Supervisor?

Running:

```bash
php artisan laravels start
```

starts LaravelS, but it does not provide a complete process recovery mechanism.

If the process exits unexpectedly, it must be started again manually.

Supervisor provides process management capabilities:

- Automatically starts LaravelS when Supervisor starts.
- Restarts the process after unexpected exits.
- Centralizes process status and log management.
- Allows the service to be controlled through `supervisorctl`.

One important requirement is to disable Swoole's daemon mode.

In `config/laravels.php`:

```php
'daemonize' => env('LARAVELS_DAEMONIZE', false),
```

In `.env`:

```dotenv
LARAVELS_DAEMONIZE=false
```

Supervisor should manage LaravelS as a foreground process.

If LaravelS daemonizes itself, Supervisor may detect that its original child process has exited and repeatedly attempt to restart it.

## 5. Configuring Supervisor

Create a Supervisor configuration file:

```text
/etc/supervisor/conf.d/m.demo.cc-laravels.ini
```

Use the following configuration:

```ini
[program:m-demo-laravels]
directory=/var/www/m.demo.cc
command=/usr/local/bin/php -d disable_functions="" /var/www/m.demo.cc/artisan laravels start

user=nobody
numprocs=1

autostart=true
autorestart=true
startsecs=3

stopsignal=TERM
stopwaitsecs=10
stopasgroup=true
killasgroup=true

redirect_stderr=true
stdout_logfile=/var/www/m.demo.cc/storage/logs/supervisor-laravels.log
stdout_logfile_maxbytes=20MB
stdout_logfile_backups=5
```

Before applying the configuration, verify the PHP executable:

```bash
sudo docker exec php7234-cron-demo which php
```

Check the execution user:

```bash
sudo docker exec php7234-cron-demo id nobody
```

If PHP is not located at `/usr/local/bin/php`, update the `command` accordingly.

### Important Supervisor options

| Option | Description |
|---|---|
| `user` | Runs the process under a specified user |
| `autostart` | Starts the process when Supervisor starts |
| `autorestart` | Restarts the process after unexpected exits |
| `startsecs` | Defines the minimum successful startup duration |
| `stopsignal` | Specifies the shutdown signal |
| `stopwaitsecs` | Maximum graceful shutdown waiting time |
| `stopasgroup` | Sends the stop signal to the entire process group |
| `killasgroup` | Terminates the entire process group if necessary |

The last two options are especially important for LaravelS.

Swoole creates multiple processes, including a master process and worker processes. Supervisor must be able to manage the entire process group rather than just the original PHP process.

## 6. Fixing Permission Denied Errors

After Supervisor was configured, LaravelS reported:

```text
open(/var/www/m.demo.cc/storage/logs/swoole-2026-12.log)
failed. Error: Permission denied[13]
```

Another error appeared when LaravelS attempted to create its PID file:

```text
file_put_contents():
open(/var/www/m.demo.cc/storage/laravels.pid)
failed, Error: Permission denied[13]
```

Laravel requires write access to runtime directories, especially:

```text
storage/
bootstrap/cache/
```

Since the process runs as `nobody`, these directories must be writable by the corresponding numeric UID and GID.

First, check the IDs inside the container:

```bash
sudo docker exec php7234-cron-demo id nobody
```

For example:

```text
uid=65534(nobody) gid=65534(nobody)
```

Apply the corresponding ownership on the host:

```bash
sudo chown -R 65534:65534 \
  /mnt/www/m.demo.cc/storage \
  /mnt/www/m.demo.cc/bootstrap/cache

sudo chmod -R 775 \
  /mnt/www/m.demo.cc/storage \
  /mnt/www/m.demo.cc/bootstrap/cache
```

Replace the example IDs with the actual values returned by the container.

### Why UID and GID matter

Docker bind mounts share the underlying host filesystem.

Linux permissions are based on numeric UID and GID rather than usernames.

For example, `nobody` inside a container may have UID `65534`, while the host's `nobody` account may use a different number.

Matching usernames does not guarantee that file permissions will work.

### Why is the Supervisor log owned by root?

The following output may appear:

```text
-rw-r--r-- 1 root root 2.4K supervisor-laravels.log
```

This does not necessarily mean LaravelS is running as root.

Supervisor may run as root and create the redirected output log file itself. Its child process can still run as `nobody`.

The ownership of the Supervisor output file and the permissions required by the Laravel application are separate concerns.

### Protecting the .env file

The application process must also be able to read `.env` if Laravel loads its environment variables from that file.

Avoid using `chmod 644` as a default solution because `.env` may contain database credentials, API keys, and other secrets.

A dedicated group or carefully configured ACL permissions is a better approach. It allows `nobody` to read the required file without making sensitive configuration globally readable.

## 7. Finding Processes Occupying Port 5202

Another startup failure occurred:

```text
PHP Fatal error: Uncaught Swoole\Exception:
failed to listen server port[0.0.0.0:5202],
Error: Address in use[98]
```

This means another process is already listening on port `5202`.

A common cause is an old LaravelS process that was started in daemon mode or child processes that were not properly terminated.

Searching with:

```bash
ps aux | grep laravels
```

may not always find the process because Swoole can modify process names.

### Identify the listening socket through /proc

The decimal port `5202` is hexadecimal `1452`.

The following command can help identify the process holding the listening socket inside the container:

```bash
sudo docker exec php7234-cron-demo sh -c '
  inode=$(awk "\$2 ~ /:1452$/ && \$4 == \"0A\" {print \$10}" \
    /proc/net/tcp /proc/net/tcp6 2>/dev/null)

  [ -n "$inode" ] &&
  ls -l /proc/[0-9]*/fd/* 2>/dev/null |
  grep "socket:\[$inode\]" |
  awk -F/ "{print \$3}" |
  sort -u |
  xargs -r ps -fp
'
```

This locates processes associated with the listening socket.

If a stale LaravelS process is identified, terminate the appropriate process and verify that port `5202` has been released.

Avoid killing every PHP process in a shared container because other applications may be running in the same environment.

## 8. Troubleshooting Supervisor ERROR (spawn error)

After switching the Supervisor execution user to `nobody`, the following error appeared:

```text
m-demo-laravels: stopped
m-demo-laravels: ERROR (spawn error)
```

A `spawn error` means Supervisor could not successfully start or maintain the process.

Common causes include:

- An incorrect PHP executable path.
- Insufficient filesystem permissions.
- LaravelS still running in daemon mode.
- Port `5202` already being occupied.
- Swoole child processes remaining alive after the parent process exits.

In this case, the application logs eventually revealed the actual problem:

```text
failed to listen server port[0.0.0.0:5202],
Error: Address in use[98]
```

The Supervisor configuration was updated with the following options:

```ini
stopsignal=TERM
stopwaitsecs=10
stopasgroup=true
killasgroup=true
```

These settings improve process shutdown handling and help prevent orphaned Swoole workers from holding the listening port.

After modifying the configuration, reload it:

```bash
sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf reread

sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf update
```

If old processes are still holding the port, clean them up before starting LaravelS again.

Start the program:

```bash
sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf start m-demo-laravels
```

Check the status:

```bash
sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf status m-demo-laravels
```

The expected output looks like this:

```text
m-demo-laravels RUNNING pid 4374, uptime 0:00:08
```

This confirms that Supervisor has successfully started and is managing LaravelS.

## 9. Supervisor vs. LaravelS Reload

One important question during deployment was:

If LaravelS already provides `php artisan laravels reload`, why is Supervisor necessary?

The answer is that these mechanisms have different responsibilities.

### LaravelS reload: Graceful worker reloads

When application code changes, execute:

```bash
sudo docker exec \
  -u nobody \
  -w /var/www/m.demo.cc \
  php7234-cron-demo \
  php -d disable_functions="" artisan laravels reload
```

The reload command asks the running LaravelS master process to reload its workers.

This is useful for deploying updated application code without performing a full service restart.

However, the master process must still be running.

If the master process has already crashed, the PID file may no longer exist, and `reload` cannot start the application from scratch.

### Supervisor: Process monitoring and recovery

Supervisor handles process lifecycle management:

- Starts LaravelS when Supervisor starts.
- Restarts LaravelS after unexpected process exits.
- Manages the application process.
- Provides centralized process status and control.

With `autorestart=true`, Supervisor attempts to restart LaravelS when its managed process exits unexpectedly.

If the Docker container itself is recreated or restarted, Supervisor must also be configured to start as part of the container's startup process.

Supervisor cannot recover a process inside a container that no longer exists.

### Recommended workflow

| Scenario | Recommended mechanism |
|---|---|
| Initial application startup | Supervisor `autostart` |
| Application code deployment | `php artisan laravels reload` |
| Unexpected LaravelS process exit | Supervisor `autorestart` |
| Docker container restart | Container startup + Supervisor |
| Swoole configuration changes | Controlled Supervisor restart |
| Supervisor configuration changes | `reread` and `update` |

The distinction is straightforward:

**LaravelS reload handles application updates, while Supervisor handles process lifecycle and recovery.**

They complement each other rather than replace each other.

## 10. Production Deployment Checklist

Before deploying LaravelS in Docker, verify the following:

- [ ] Nginx upstream points to the correct PHP container.
- [ ] Nginx and LaravelS share the same Docker network.
- [ ] Port `5202` is listening inside the correct container.
- [ ] Swoole configuration matches the installed version.
- [ ] `daemonize` is set to `false`.
- [ ] Supervisor manages LaravelS as a foreground process.
- [ ] The intended execution user is configured.
- [ ] Container UID/GID matches the ownership of writable host directories.
- [ ] `storage/` and `bootstrap/cache/` are writable.
- [ ] `.env` is readable without unnecessarily exposing secrets.
- [ ] `stopasgroup` and `killasgroup` are enabled.
- [ ] Supervisor reports `RUNNING`.
- [ ] Nginx successfully proxies requests to LaravelS.

## Conclusion

Deploying LaravelS in Docker involves more than running `php artisan laravels start`.

The application must run in the correct container, Nginx must target the correct internal service, filesystem permissions must match the execution user, and Swoole processes must be shut down correctly.

Supervisor provides automatic startup and process recovery, while LaravelS provides graceful worker reloads during application deployments.

Understanding the distinction between these responsibilities makes the deployment easier to maintain, troubleshoot, and operate in production.

