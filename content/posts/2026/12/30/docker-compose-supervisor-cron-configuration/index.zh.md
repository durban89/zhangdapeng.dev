+++
title = "在 Docker Compose 中管理 Supervisor 和 Cron 配置"
slug = "docker-compose-supervisor-cron-configuration"
date = 2026-12-30T12:37:00+08:00
lastmod = 2026-12-30T12:37:00+08:00
draft = false
description = "介绍如何在基于 Ubuntu 22.04 的 PHP Docker 容器中，通过 Docker Compose 目录挂载管理 Supervisor 和 Cron 配置，实现配置热更新，无需频繁重建容器。"
tags = ["Docker", "Docker Compose", "Supervisor", "Cron", "PHP", "Ubuntu"]
categories = ["Docker"]

toc = true

image = "cover.png"
image_alt = "Managing Supervisor and Cron configurations in Docker Compose with PHP 8.5.12 on Ubuntu 22.04"


+++

# 在 Docker Compose 中管理 Supervisor 和 Cron 配置

在使用 Docker 容器运行 PHP 应用程序时，如果将所有配置文件直接写入 Docker 镜像，后续维护和修改配置可能会变得比较麻烦。

例如，一个 PHP 容器可能需要同时运行多个服务：

- PHP-FPM：处理 PHP 请求。
- Supervisor：管理后台进程和 Worker。
- Cron：执行定时任务。
- Laravel Scheduler：运行 Laravel 框架定义的计划任务。

与其每次修改配置都进入运行中的容器手动操作，不如将配置文件统一放在宿主机上，再通过 Docker Compose 的 Volume 挂载到容器内部。

这种方式不仅可以让配置管理更加清晰，还能在不重建 Docker 镜像的情况下完成大部分配置更新。

本文以基于 Ubuntu 22.04 的 PHP 8.5.12 容器为例，介绍如何实现 Supervisor 和 Cron 的外部配置管理。

## 1. 环境介绍

本文使用的环境如下：

| 组件 | 配置 |
|---|---|
| 操作系统 | Ubuntu 22.04 |
| PHP 版本 | PHP 8.5.12 |
| 容器运行环境 | Docker |
| 容器编排 | Docker Compose |
| 进程管理 | Supervisor |
| 定时任务 | Cron |
| 应用框架 | Laravel |

容器名称为 `php8512-demo3-server`。

容器主要负责以下工作：

1. 运行 PHP-FPM。
2. 使用 Supervisor 管理应用后台进程。
3. 使用 Cron 执行 Laravel 定时任务。

## 2. 将 Supervisor 配置文件放到宿主机管理

Supervisor 默认通过 `supervisord.conf` 中的 `[include]` 配置加载其他配置文件。

通常情况下，默认配置如下：

```ini
[include]
files = conf.d/*.ini
```

这种写法只能匹配 `conf.d` 目录下的 `.ini` 文件，无法直接匹配其子目录中的配置文件。

例如，原本的目录结构：

```text
/etc/supervisor/
├── supervisord.conf
└── conf.d/
    ├── worker.ini
    └── queue.ini
```

如果希望按照业务模块划分配置文件，可以使用下面的目录结构：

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

此时，需要修改 Supervisor 的 `[include]` 配置：

```ini
[include]
files = conf.d/*.ini conf.d/*/*.ini
```

这样就可以同时匹配：

- `conf.d/*.ini`
- `conf.d/*/*.ini`

**注意：** Supervisor 底层使用 Python 的 glob 匹配机制，不能直接假设 `**` 就能实现任意深度的递归匹配。显式指定匹配规则更加可靠。

如果还需要支持更深层级的目录，例如 `conf.d/a/b/`，可以继续添加对应规则：

```ini
[include]
files = conf.d/*.ini conf.d/*/*.ini conf.d/*/*/*.ini
```

### 完整的 supervisord.conf 配置

下面是本文使用的简化配置：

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

这里将 Supervisor 日志路径设置为：

```text
/usr/local/var/log/supervisord.log
```

由于该目录已经通过 Docker Volume 挂载到宿主机，因此可以直接在宿主机查看 Supervisor 的运行日志，无需进入容器。

## 3. 将 Cron 定时任务放到宿主机管理

另一个需要解决的问题是 Cron 定时任务的管理。

如果直接在运行中的容器内部修改 Crontab，那么容器重建后，这些修改可能会丢失。

更好的方式是将 Cron 配置文件放在宿主机上，在容器启动时通过 `crontab` 命令导入。

### 3.1 创建宿主机配置目录

首先创建以下目录结构：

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

其中，`root` 文件用于保存容器内部需要执行的 Cron 定时任务。

### 3.2 配置 Laravel Scheduler

对于 Laravel 项目，可以使用下面的 Cron 配置，每分钟执行一次 Laravel Scheduler：

```cron
* * * * * cd /var/www/demo3-server/ && /usr/local/bin/php artisan schedule:run >> /var/log/cron.log 2>&1
```

这条命令主要完成三个操作：

1. 每分钟执行一次。
2. 切换到 Laravel 项目目录 `/var/www/demo3-server/`。
3. 执行 Laravel 的 `schedule:run` 命令。

同时，将标准输出和错误输出重定向到 `/var/log/cron.log`。

需要注意，容器内部必须存在对应的项目目录，并且 PHP 可执行文件路径必须与实际安装位置一致。

### 3.3 在容器启动时导入 Crontab

Ubuntu 22.04 使用标准的 Cron 实现。

这里不建议直接将宿主机文件挂载到：

```text
/var/spool/cron/crontabs/root
```

而是将宿主机的 Cron 配置目录挂载到容器内部的独立目录：

```yaml
- "./config/demo3-server/cron:/etc/custom-cron:ro"
```

然后在容器启动时执行：

```bash
crontab /etc/custom-cron/root
```

这种方式有几个优点：

- 宿主机统一维护 Cron 配置。
- 通过标准的 `crontab` 命令导入任务。
- 容器内部只读挂载配置文件。
- 修改定时任务时不需要重新构建 Docker 镜像。

需要注意的是，修改宿主机上的配置文件并不会自动更新已经安装的 Crontab。修改后仍然需要重新执行一次导入命令。

## 4. 最终 Docker Compose 配置

完成 Supervisor 和 Cron 的外部配置管理后，Docker Compose 配置可以简化为下面这样：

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

### 为什么选择挂载整个 Supervisor 目录？

相比于分别挂载配置文件：

```yaml
- "./config/demo3-server/supervisor/supervisord.conf:/etc/supervisor/supervisord.conf:ro"
- "./config/demo3-server/supervisor/conf.d:/etc/supervisor/conf.d:ro"
```

这里选择直接挂载整个目录：

```yaml
- "./config/demo3-server/supervisor/:/etc/supervisor/:ro"
```

这样可以简化 Docker Compose 配置，同时避免单文件 Bind Mount 常见的 inode 问题。

例如，使用 Vim 等编辑器修改文件时，某些编辑器会通过创建临时文件并执行原子重命名的方式保存内容。

对于单文件挂载，容器可能仍然引用旧的 inode，因此无法及时看到宿主机替换后的文件内容。

挂载整个目录可以避免这一类单文件挂载问题，使容器能够看到目录中新增或替换的配置文件。

此外，`:ro` 表示容器内部只能读取这些配置文件，配置修改仍然由宿主机负责。

**注意：** 宿主机的 `supervisor` 目录必须包含容器运行所需要的完整配置结构，包括 `supervisord.conf` 和 `conf.d/`。

## 5. 部署并验证配置

完成宿主机目录和配置文件准备后，执行以下命令重新创建容器：

```bash
docker compose up -d --force-recreate php8512-demo3-server
```

这样可以确保新的 Volume 挂载和启动命令生效。

### 5.1 验证 Cron 配置

检查新的定时任务是否已经成功导入：

```bash
docker exec php8512-demo3-server crontab -l
```

预期输出：

```cron
* * * * * cd /var/www/demo3-server/ && /usr/local/bin/php artisan schedule:run >> /var/log/cron.log 2>&1
```

### 5.2 验证 Supervisor 进程

检查 Supervisor 管理的进程状态：

```bash
docker exec php8512-demo3-server supervisorctl status
```

该命令会显示当前 Supervisor 配置的各个程序及其运行状态。

### 5.3 验证 Cron 进程

Ubuntu 使用的是 `cron`，而不是 Alpine Linux 中常见的 `crond`。

可以通过以下命令检查 Cron 守护进程是否正常运行：

```bash
docker exec php8512-demo3-server pgrep -a cron
```

如果正常运行，可以看到对应的 Cron 进程。

## 6. 无需重建容器即可更新配置

这种配置管理方式最大的优势之一，就是后续修改配置时，大多数情况下不需要重新构建 Docker 镜像，也不需要重新创建容器。

### 6.1 更新 Supervisor 配置

在宿主机修改 Supervisor 的 `.ini` 配置文件后，执行：

```bash
docker exec php8512-demo3-server supervisorctl reread
docker exec php8512-demo3-server supervisorctl update
```

两个命令分别负责：

- `reread`：重新读取配置文件，检测配置变化。
- `update`：根据配置变化更新对应的进程，必要时启动、停止或重启程序。

如果修改的是主配置文件 `supervisord.conf`，则可能需要重新加载 Supervisor 或重启容器。

### 6.2 更新 Cron 配置

在宿主机修改：

```text
./config/demo3-server/cron/root
```

然后执行：

```bash
docker exec php8512-demo3-server crontab /etc/custom-cron/root
```

新的 Cron 配置就会立即安装。

整个过程不需要重启容器。

## 7. 其他需要注意的问题

虽然这种方式简化了配置管理，但在实际使用中，仍然有几个细节值得注意。

### 7.1 Cron 的运行环境变量比较有限

Cron 不会自动继承交互式 Shell 中的所有环境变量。

如果 Laravel 应用依赖环境变量，需要确保应用能够通过 `.env` 文件读取所需配置，或者显式配置必要的环境变量。

另外，建议使用 PHP 的绝对路径：

```bash
/usr/local/bin/php
```

这样可以避免依赖 Shell 的 `PATH` 环境变量。

### 7.2 确认项目挂载路径

当前 Cron 命令使用的是：

```bash
cd /var/www/demo3-server/
```

因此，需要确保 Docker Compose 中正确挂载了项目目录：

```yaml
- "/usr/local/openresty/nginx/html/demo3-server:/var/www/demo3-server"
```

否则 Laravel Scheduler 将无法找到应用程序，导致定时任务执行失败。

### 7.3 持久化 Cron 日志

当前 Cron 命令将日志写入：

```text
/var/log/cron.log
```

但是 Docker Compose 中挂载的是：

```yaml
- "/usr/local/var/log/:/usr/local/var/log/"
```

这两个目录并不相同。

如果希望 Cron 日志也能直接通过宿主机现有的日志挂载目录查看，可以将 Cron 命令调整为：

```cron
* * * * * cd /var/www/demo3-server/ && /usr/local/bin/php artisan schedule:run >> /usr/local/var/log/cron.log 2>&1
```

这样 Supervisor 和 Cron 的日志都可以统一保存在已经挂载的日志目录中。

### 7.4 关于容器进程管理

本文保留了现有的启动方式：先启动 Supervisor 和 PHP-FPM，最后以前台模式运行 Cron。

在生产环境中，可以考虑使用 `exec` 作为最后一个前台进程，或者采用更加完善的进程管理方案，以便更好地处理容器停止信号和子进程生命周期。

随着应用规模扩大，也可以考虑将 PHP-FPM、后台 Worker 和 Cron 拆分成独立容器，进一步降低服务之间的耦合。

## 总结

将 Supervisor 和 Cron 配置从 Docker 镜像中独立出来，可以让 PHP 容器的维护和更新变得更加简单。

本文主要完成了以下改进：

1. **外部管理 Supervisor 配置：** 将进程管理配置保存在宿主机，通过目录挂载同步到容器内部。
2. **支持灵活的配置加载：** 使用明确的 glob 匹配规则，让 Supervisor 能够加载子目录中的配置文件。
3. **外部管理 Cron 配置：** 将定时任务保存在宿主机，通过 `crontab` 命令导入容器。
4. **简化部署流程：** 不再需要为了修改配置而频繁重新构建 Docker 镜像。
5. **支持配置热更新：** 通过 `supervisorctl update` 和 `crontab` 命令更新配置，无需重新创建容器。

这种方式非常适合在 Ubuntu Docker 环境中同时运行 PHP-FPM、Supervisor 和 Cron 的场景。

它不仅让配置管理更加清晰，也为后续增加后台 Worker 和定时任务提供了更容易维护的基础架构。
