+++
title = "使用 Supervisor 管理 Laravel 队列 Worker"
slug = "laravel-queue-workers-supervisor-configuration"
date = 2026-12-23T10:00:00+08:00
lastmod = 2026-12-23T10:00:00+08:00
description = "学习如何使用 Supervisor 管理 Laravel 队列 Worker，包括自定义队列消费、多进程配置、多队列管理，以及将 Supervisor 配置纳入 Git 版本控制和自动部署。"
tags = ["Laravel", "Supervisor", "Queue", "PHP", "DevOps"]
categories = ["Development"]

image = "cover.png"
image_alt = "Laravel Queue Workers with Supervisor, illustrating custom queues, multiple worker processes, process management, and Git deployment."
+++

# 使用 Supervisor 管理 Laravel 队列 Worker

Laravel 队列系统可以将耗时任务放到后台执行，避免阻塞当前 HTTP 请求。例如，用户注册后执行数据同步、发送通知、处理业务数据等操作，都可以通过队列完成。

在实际项目中，仅仅将任务分发到队列还不够。我们还需要启动队列 Worker，让它持续监听指定队列并处理待执行的任务。

对于生产环境，Supervisor 是管理 Laravel 队列 Worker 的常见方案。它能够持续运行 Worker 进程，并在进程意外退出时自动重新启动。

本文将介绍如何使用 Supervisor 管理 Laravel 队列 Worker，以及如何将 Supervisor 配置文件放在项目仓库中，通过 Git 进行统一管理。

## 1. 将 Job 分发到指定队列

Laravel 支持通过 `onQueue()` 将 Job 分发到指定队列。

例如，用户注册时需要执行 `UserDataJob`：

```php
dispatch(
    (new UserDataJob(
        $userId,
        json_encode($params),
        'register'
    ))->onQueue('user-data-job')
);
```

这里的 `user-data-job` 是自定义队列名称。

执行 `dispatch()` 后，任务会进入配置的队列驱动，例如 Redis 或 Database，等待 Worker 消费。

需要注意的是，**任务分发和任务消费是两个不同的过程**：

- `dispatch()`：负责将任务放入队列。
- `queue:work`：负责从队列中获取任务并执行。
- Supervisor：负责管理和维护 Worker 进程。

因此，如果任务已经通过 `dispatch()` 分发，就不需要再通过 Laravel Scheduler 重复分发一次。接下来需要配置的是对应队列的消费者。

## 2. 使用 Laravel Queue Worker 消费任务

Laravel 提供了 `queue:work` 命令，用于启动队列消费者。

如果只需要监听 `user-data-job` 队列，可以执行：

```bash
php artisan queue:work --queue=user-data-job
```

如果需要同时监听自定义队列和默认队列，可以使用逗号分隔：

```bash
php artisan queue:work --queue=user-data-job,default
```

Worker 会按照队列名称的顺序处理任务，优先检查排在前面的队列。

不过，直接在终端运行 `queue:work` 并不适合生产环境。因为 Worker 是常驻进程，如果终端关闭或进程异常退出，就可能停止消费任务。

因此，生产环境通常需要使用 Supervisor 来管理 Worker。

## 3. Cron 与 Supervisor 的区别

除了 Supervisor，也可以通过系统 Cron 定时启动 Laravel 队列 Worker。

例如，在 `routes/console.php` 中添加：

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

然后在系统 Crontab 中配置 Laravel Scheduler：

```bash
* * * * * cd /var/www/your-project && php artisan schedule:run >> /dev/null 2>&1
```

这种方式每分钟启动一次 Worker，处理完当前队列中的任务后退出。

它适合任务量较少、可以接受一定处理延迟，或者服务器无法安装 Supervisor 的环境。

但对于生产环境，Supervisor 通常是更合适的选择。

### Cron 与 Supervisor 对比

| 对比维度 | Cron + queue:work | Supervisor |
| --- | --- | --- |
| 任务处理时机 | 定时启动，可能等待下一次调度 | Worker 常驻，任务入队后即可处理 |
| 进程管理 | 依赖 Cron 定时启动 | 持续管理 Worker 进程 |
| 异常恢复 | 等待下一次 Cron 调度 | 可以自动重新启动异常退出的进程 |
| 并发配置 | 受调度和重叠锁影响 | 可以通过 numprocs 配置多个进程 |
| 资源开销 | 需要反复启动 Laravel | 常驻进程，避免反复引导 Laravel |
| 部署维护 | 相对简单 | 需要管理 Supervisor 配置和 Worker 重启 |

对于需要及时处理任务的生产环境，建议优先使用 Supervisor。

如果使用 Supervisor 管理 Worker，需要删除之前通过 Scheduler 配置的 `queue:work` 定时命令，避免两种方式同时消费同一个队列。

## 4. 创建 Supervisor 配置文件

首先，需要在服务器上安装并运行 Supervisor。

不同 Linux 发行版的配置目录可能不同：

- Ubuntu / Debian：`/etc/supervisor/conf.d/`
- CentOS / RHEL：`/etc/supervisord.d/`

创建一个配置文件：

```bash
sudo nano /etc/supervisor/conf.d/laravel-workers.conf
```

下面是一个 Worker 配置示例：

```ini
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
```

这里需要根据实际服务器环境调整项目路径、PHP 命令路径、运行用户和日志路径。

主要参数说明：

| 参数 | 说明 |
| --- | --- |
| `command` | Worker 实际执行的命令 |
| `autostart` | Supervisor 启动时自动启动 Worker |
| `autorestart` | Worker 退出后自动重新启动 |
| `stopasgroup` | 停止进程时同时处理整个进程组 |
| `killasgroup` | 强制终止时同时处理整个进程组 |
| `user` | 指定 Worker 的运行用户 |
| `numprocs` | 同时启动的 Worker 进程数量 |
| `stdout_logfile` | Worker 输出日志文件 |
| `stopwaitsecs` | 停止进程前等待的最大时间 |
| `--sleep=3` | 没有任务时等待 3 秒后再次检查 |
| `--tries=3` | 任务失败后的最大尝试次数 |
| `--max-time=3600` | Worker 运行一小时后退出，由 Supervisor 重新启动 |

其中，`numprocs=2` 表示同时启动两个 Worker 进程，提高队列的并发消费能力。

配置完成后，执行以下命令加载并启动：

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start laravel-worker-user-data:*
```

检查进程状态：

```bash
sudo supervisorctl status
```

正常情况下，Worker 应显示为 `RUNNING`。

## 5. 将多个队列配置在同一个 Supervisor 文件中

在实际项目中，通常不止一个业务队列。

例如：

- `user-data-job`：处理用户数据。
- `default`：处理常规业务任务。
- `emails`：处理邮件发送任务。

如果为每个队列单独创建一个 Supervisor 配置文件，随着队列数量增加，配置文件也会越来越多。

实际上，Supervisor 允许在同一个配置文件中定义多个 `[program:...]` 区块。

例如，可以统一放在：

```text
deploy/
└── supervisor/
    └── laravel-workers.conf
```

配置内容如下：

```ini
; User data queue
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


; Default queue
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


; Email queue
[program:laravel-worker-emails]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/your-project/artisan queue:work --queue=emails --sleep=3 --tries=3 --max-time=3600

autostart=true
autorestart=true
stopasgroup=true
killasgroup=true

user=www-data
numprocs=1

redirect_stderr=true
stdout_logfile=/var/www/your-project/storage/logs/worker-emails.log
stopwaitsecs=3600


; Group all Laravel workers
[group:laravel-workers]
programs=laravel-worker-user-data,laravel-worker-default,laravel-worker-emails
```

这样，所有队列 Worker 都可以在一个配置文件中统一管理。

### 为什么使用多个 program 区块？

不同队列使用独立的 Worker 进程，可以更灵活地分配资源。

例如：

- 用户数据队列配置两个 Worker。
- 默认队列配置一个 Worker。
- 邮件队列配置一个 Worker。

如果默认队列中存在耗时任务，也不会直接占用用户数据队列的 Worker。

此外，通过 `[group:laravel-workers]` 可以将多个 Worker 归为一组。

例如，统一重启所有 Worker：

```bash
sudo supervisorctl restart laravel-workers:*
```

### 另一种方式：一个 Worker 监听多个队列

如果业务比较简单，也可以只使用一个 `[program:...]` 区块：

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/your-project/artisan queue:work --queue=user-data-job,default,emails --sleep=3 --tries=3 --max-time=3600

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

这种方式配置简单，但多个队列共享同一组 Worker 进程。

如果某个队列中存在耗时任务，可能影响其他队列的处理及时性。因此，对于需要独立控制并发量和资源分配的业务，建议使用多个 `[program:...]` 区块。

## 6. 让 Supervisor 配置跟随 Git 项目管理

在实际开发中，Supervisor 配置不应该只保存在服务器的 `/etc/supervisor/` 目录中。

如果配置只存在于服务器上，就很难通过 Git 追踪变更，也不方便在开发、测试和生产环境之间保持一致。

更好的方式是：

1. 将 Supervisor 配置文件放到项目仓库中。
2. 通过 Git 进行版本管理。
3. 在服务器上使用软链接，将项目中的配置文件连接到 Supervisor 系统配置目录。
4. 部署时重新加载 Supervisor 配置。

### 6.1 在项目中创建配置文件

在项目根目录创建：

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

将前面定义的多队列 Supervisor 配置写入：

```text
deploy/supervisor/laravel-workers.conf
```

然后提交到 Git：

```bash
git add deploy/supervisor/laravel-workers.conf

git commit -m "chore: add Laravel Supervisor worker configuration"
```

这样，Supervisor 配置就成为项目代码的一部分，可以跟随项目一起进行版本管理。

### 6.2 在服务器上创建软链接

项目部署到服务器后，需要将仓库中的配置文件链接到 Supervisor 系统配置目录。

Ubuntu / Debian：

```bash
sudo ln -s \
    /var/www/your-project/deploy/supervisor/laravel-workers.conf \
    /etc/supervisor/conf.d/laravel-workers.conf
```

CentOS / RHEL：

```bash
sudo ln -s \
    /var/www/your-project/deploy/supervisor/laravel-workers.conf \
    /etc/supervisord.d/laravel-workers.ini
```

注意：Supervisor 的配置文件扩展名取决于系统中的主配置文件及其 `include` 规则。上面的 `.conf` 和 `.ini` 是常见示例，应确保实际文件名符合服务器的加载规则。

建立软链接后，重新加载配置：

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

之后，Supervisor 就会读取项目仓库中的配置文件。

### 6.3 配合自动部署脚本

配置跟随项目管理后，每次更新 Supervisor 配置，都不需要再手动编辑服务器上的系统配置文件。

只需要在部署脚本中增加对应命令：

```bash
#!/bin/bash

set -e

# 1. Pull latest code
git pull origin main

# 2. Reload Supervisor configuration
sudo supervisorctl reread
sudo supervisorctl update

# 3. Restart Laravel queue workers gracefully
php artisan queue:restart
```

其中：

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

用于重新读取和应用发生变化的 Supervisor 配置。

而：

```bash
php artisan queue:restart
```

用于通知 Laravel 队列 Worker 在完成当前任务后优雅退出。

由于 Worker 是常驻进程，它不会自动加载部署后的新 PHP 代码。执行 `queue:restart` 后，Supervisor 会根据 `autorestart=true` 自动启动新的 Worker 进程，使其加载最新代码。

需要区分的是：`supervisorctl reread` 和 `update` 主要处理 Supervisor 配置变化，而 `queue:restart` 负责让 Laravel Worker 重新加载业务代码。

## 7. 多环境部署时的配置管理

如果开发环境、测试环境和生产环境的项目路径或运行用户不同，例如：

```text
开发环境：/home/developer/project
测试环境：/var/www/test-project
生产环境：/var/www/production-project
```

那么直接将服务器绝对路径写入 Git 中的配置文件，可能导致配置无法在不同环境中直接复用。

可以使用模板文件管理：

```text
deploy/
└── supervisor/
    └── laravel-workers.conf.example
```

模板中使用占位符：

```ini
command=php __PROJECT_PATH__/artisan queue:work --queue=user-data-job --sleep=3 --tries=3 --max-time=3600

stdout_logfile=__PROJECT_PATH__/storage/logs/worker-user-data.log
```

将实际生效的配置文件加入 `.gitignore`：

```gitignore
deploy/supervisor/laravel-workers.conf
```

首次部署时，从模板复制一份：

```bash
cp deploy/supervisor/laravel-workers.conf.example \
   deploy/supervisor/laravel-workers.conf
```

然后根据当前服务器环境替换项目路径、运行用户等参数。

这样既能通过 Git 管理配置模板，也能避免不同服务器的环境参数相互影响。

## 8. 部署后的检查与维护

完成配置后，可以通过以下命令检查 Worker 状态：

```bash
sudo supervisorctl status
```

查看指定 Worker 的日志：

```bash
tail -f /var/www/your-project/storage/logs/worker-user-data.log
```

重新加载 Supervisor 配置：

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

重启所有 Laravel Worker：

```bash
sudo supervisorctl restart laravel-workers:*
```

如果只是更新 Laravel 业务代码，也可以使用：

```bash
php artisan queue:restart
```

常见问题包括：

- Worker 显示 `FATAL`：检查 PHP 命令路径、项目路径和启动权限。
- Worker 无法写入日志：检查运行用户是否拥有日志目录的写入权限。
- 任务一直没有执行：确认 Worker 监听的队列名称是否与 `onQueue()` 中指定的名称一致。
- 部署后仍执行旧代码：确认是否执行了 `php artisan queue:restart`。

## 总结

Laravel 队列不仅需要正确分发任务，还需要可靠的消费者进程来处理队列中的任务。

对于生产环境，Supervisor 能够持续管理 Laravel Worker，并提供进程自动恢复和多进程并发能力。

在项目规模逐渐增加后，可以将多个队列的 Worker 配置统一放入一个 Supervisor 文件，通过不同的 `[program:...]` 区块分别管理，并使用 `[group:...]` 统一控制。

进一步将这个配置文件放入项目的 Git 仓库，再通过软链接连接到服务器的 Supervisor 配置目录，就可以让进程配置与项目代码保持同步。

这种方式不仅方便团队协作，也让部署流程更加规范，使 Laravel 队列的配置、版本管理和生产环境维护更加清晰。