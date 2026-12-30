+++
title = "解决 Laravel Queue Worker 在 Supervisor 下运行时的 PHP 警告"
slug = "fix-php-warnings-laravel-queue-worker-supervisor"
date = 2026-12-31T14:23:00+08:00
lastmod = 2026-12-31T14:23:00+08:00
description = "记录 Laravel 13 和 PHP 8.5 在 Docker 容器中通过 Supervisor 运行队列进程时出现 PHP 扩展加载警告的问题，以及通过排查 Linux 用户权限解决问题的过程。"
tags = ["Laravel", "PHP 8.5", "Docker", "Supervisor", "Queue Worker", "故障排查"]
categories = ["Laravel"]

toc = true

image = "cover.png"
image_alt = "Fixing PHP Warnings in Laravel Queue Workers Running Under Supervisor with Docker and PHP 8.5"

+++

# 解决 Laravel Queue Worker 在 Supervisor 下运行时的 PHP 警告

在 Docker 容器中使用 Supervisor 管理 Laravel 队列进程时，有时会遇到一个比较奇怪的问题：同一条 Artisan 命令，手动执行时一切正常，但是通过 Supervisor 启动时却出现大量 PHP Warning。

更令人困惑的是，即使多个 Laravel 项目运行在同一个 Docker 容器中，使用相同的 PHP 二进制文件，也可能只有其中一个项目出现这些警告。

最近，我在使用 Laravel 13 和 PHP 8.5 的项目中遇到了这个问题。经过一系列排查，最终发现问题与 Supervisor 配置中的 Linux 运行用户有关。

本文记录整个问题的表现、排查过程以及最终解决方案。

## 1. 问题现象

项目最初使用下面的命令启动 Laravel 队列进程：

```bash
php /var/www/demo-server/artisan queue:work \
    --queue=user-data-job \
    --sleep=3 \
    --tries=3 \
    --max-time=3600
```

但是通过 Supervisor 运行时，日志中会周期性出现以下内容：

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

这里实际上包含两类不同的信息：

- `Worker STOPPED Maximum run time exceeded`：队列进程达到了配置的最大运行时间。
- PHP 扩展加载警告：PHP 无法加载 OPcache 扩展，同时提示多个扩展已经被重复加载。

奇怪的是，如果直接在 Docker 容器中手动执行相同的队列命令，却不会出现这些警告：

```bash
php /var/www/demo-server/artisan queue:work \
    --queue=user-data-job
```

输出只有：

```text
INFO Processing jobs from the [user-data-job] queue.
```

这说明问题不一定出在 Laravel 队列代码本身，而可能与进程的运行环境有关。

## 2. 对比 Supervisor 配置

由于 Docker 容器中同时运行着多个 Laravel 项目，因此首先对比了其他项目的 Supervisor 配置。

其中一个正常运行的项目使用了以下配置：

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

而出现问题的项目使用了以下配置：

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

对比之后可以发现，两份配置存在几个差异：

1. 正常项目使用 `user=root`。
2. 异常项目使用 `user=nobody`。
3. 异常项目配置了 `--max-time=3600`，每个队列进程运行一小时后会主动退出。

其中，`--max-time=3600` 并不是 PHP Warning 的根本原因，它只是控制队列进程的最大运行时间。

Laravel Worker 达到最大运行时间后会主动退出，Supervisor 再根据 `autorestart=true` 重新启动进程。

真正值得关注的是两个项目使用了不同的 Linux 运行用户。

## 3. 排查 PHP 配置加载情况

为了确认是否是不同用户导致 PHP 配置加载行为出现差异，分别使用 root 和 nobody 执行 PHP CLI 命令。

首先，查看 root 用户下的 PHP 配置：

```bash
/usr/local/bin/php --ini
```

然后，使用 nobody 用户执行相同的命令：

```bash
su -s /bin/sh nobody -c "/usr/local/bin/php --ini"
```

两次执行的结果出现了明显差异。

### 3.1 使用 root 执行

```text
Configuration File (php.ini) Path: "/usr/local/lib"

Loaded Configuration File: "/usr/local/lib/php.ini"

Scan for additional .ini files in: (none)

Additional .ini files parsed: (none)
```

整个过程没有出现任何 PHP Warning。

### 3.2 使用 nobody 执行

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

这个结果非常关键。

即使没有启动 Laravel，也没有执行任何队列任务，仅仅通过不同的 Linux 用户执行 PHP CLI，就可以复现相同的警告。

这说明问题与 Laravel 业务代码、队列任务实现没有直接关系，而是与 PHP 进程的执行用户及其运行环境有关。

## 4. 理解 Supervisor 的 user 配置

Supervisor 提供了 `user` 配置项，用于指定被管理进程的操作系统运行用户。

例如：

```ini
user=root
```

或者：

```ini
user=nobody
```

这两种配置并不意味着进程拥有完全相同的运行环境。

不同 Linux 用户可能具有不同的：

- 文件和目录访问权限。
- 环境变量。
- PHP 配置文件访问权限。
- 应用目录和 Docker 挂载卷的访问权限。

在本次问题中，通过 `nobody` 执行 PHP CLI 可以稳定复现警告，而使用 `root` 执行则不会出现相同的问题。

因此，可以确定 Supervisor 的运行用户与 PHP 配置加载异常存在直接关联。

需要注意的是，不能仅凭 `Module already loaded` 就断定一定存在重复的 PHP 配置文件，也不能仅凭当前日志就认定是 `php.ini` 权限不足。

应该先对比不同用户下的实际执行结果，再确定具体原因。

## 5. 为什么修改为 root 就解决了？

在进一步检查项目文件后，发现 Docker 容器内的项目文件所有者全部都是 root。

这意味着原本的 Supervisor 配置：

```ini
user=nobody
```

与项目现有的文件权限和所有权并不匹配。

将其修改为：

```ini
user=root
```

之后，PHP Warning 立即消失。

最终修改后的 Supervisor 配置如下：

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

修改配置之后，需要重新加载 Supervisor：

```bash
supervisorctl reread
supervisorctl update
```

然后检查队列进程状态：

```bash
supervisorctl status
```

完成上述操作后，队列进程可以正常启动，不再出现之前的 PHP 扩展加载警告。

## 6. 安全性与权限方面的注意事项

虽然将 Supervisor 的运行用户修改为 root 可以解决当前问题，但这并不意味着所有生产环境中的队列进程都应该使用 root 运行。

在实际项目中，还需要考虑以下几个方面。

### 6.1 进程安全隔离

使用 root 运行队列进程，意味着进程在容器内部拥有更高的操作权限。

如果应用代码或队列任务存在安全漏洞，攻击者可能获得更大的操作空间。

因此，在生产环境中，优先考虑使用专门的应用运行用户，并遵循最小权限原则。

### 6.2 文件所有权

如果 Laravel 项目目录通过 Docker Volume 挂载到了宿主机，那么容器内以 root 身份创建的文件，也可能在宿主机上显示为 root 所有。

这可能导致普通开发用户无法直接修改或删除相关文件。

### 6.3 共享目录权限

Laravel 队列进程需要对以下目录拥有写入权限：

```text
storage/
bootstrap/cache/
```

如果 PHP-FPM 和 Queue Worker 使用不同的 Linux 用户，需要确保它们能够正常访问共享的日志、缓存和业务文件。

对于长期运行的生产环境，建议使用专门的应用用户，并合理配置目录所有权和读写权限。

## 7. 常用排查命令

当 PHP CLI 在终端手动执行与 Supervisor 执行时表现不一致，可以使用下面这些命令进行排查。

**检查 PHP 二进制文件路径：**

```bash
which php

/usr/local/bin/php -v
```

**查看 PHP 加载的配置文件：**

```bash
/usr/local/bin/php --ini
```

**对比不同用户下的 PHP 配置：**

```bash
/usr/local/bin/php --ini

su -s /bin/sh nobody -c "/usr/local/bin/php --ini"
```

**检查 PHP 相关环境变量：**

```bash
env | grep -i php

su -s /bin/sh nobody -c "env | grep -i php"
```

**检查 PHP 配置文件权限：**

```bash
ls -la /usr/local/lib/php.ini

ls -la /usr/local/etc/php/

ls -la /usr/local/etc/php/conf.d/
```

**检查 Laravel 项目目录权限：**

```bash
ls -ld /var/www/demo-server/storage

ls -ld /var/www/demo-server/bootstrap/cache
```

通过这些命令，可以逐步区分 PHP 配置问题、Supervisor 用户配置问题以及文件系统权限问题。

## 总结

这次问题让我意识到一个容易被忽略的细节：同一条 PHP 命令，在不同的执行环境下，可能产生完全不同的结果。

即使多个 Laravel 项目运行在同一个 Docker 容器中，并且使用相同的 PHP 二进制文件，Supervisor 配置中的运行用户不同，也可能导致 PHP 出现不同的运行行为。

本次排查最终确认：

- Laravel 13 和 PHP 8.5 本身并不是问题的根源。
- `--max-time=3600` 只是控制队列进程的最大运行时间，并不是 PHP Warning 的原因。
- 使用 `nobody` 执行 PHP CLI 可以复现相同的扩展加载警告。
- 将 Supervisor 的运行用户从 `nobody` 修改为 `root` 后，PHP Warning 消失。
- 项目文件原本就属于 root，因此修改后也与现有容器内的文件所有权保持一致。

**核心经验：** 当 PHP CLI 在手动执行和 Supervisor 管理下表现不一致时，不要急着修改 Laravel 代码或者重新安装 PHP 扩展。先检查 PHP 二进制文件、运行用户、环境变量以及文件权限。

有时候，一个简单的 Supervisor `user` 配置差异，就可能成为整个问题的关键。
