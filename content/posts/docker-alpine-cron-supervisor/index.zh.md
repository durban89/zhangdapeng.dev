+++
title = "Docker 中使用 Alpine Linux 和 Supervisor 配置 Cron 定时任务"
date = 2026-12-15T09:00:00+08:00
lastmod = 2026-12-15T09:00:00+08:00
slug = "docker-alpine-cron-supervisor"
description = "介绍如何在基于 Alpine Linux 的 Docker 容器中使用 BusyBox crond 和 Supervisor 配置定时任务，并解决文件挂载不同步及 crontab 执行错误等问题。"
categories = ["Development", "Docker", "Linux"]
tags = ["Docker", "Alpine Linux", "Cron", "BusyBox", "Supervisor", "PHP"]

toc = true

image = "cover.png"
image_alt = "Docker Alpine Linux 容器架构，展示 PHP CLI、BusyBox Cron、Supervisor 和 Laravel 定时任务之间的关系"
+++

## 前言

在使用 Docker 部署 PHP 应用时，通常需要将 Web 服务、队列任务和定时任务分开运行。

一种常见的方案是使用独立的 PHP CLI 容器，基于 Alpine Linux，通过 BusyBox crond 执行定时任务，并使用 Supervisor 管理后台进程。

这种方式可以保持容器轻量，同时支持多个后台进程运行。

但在实际配置过程中，可能会遇到一些问题：

- 修改宿主机上的 crontab 文件后，容器内的文件没有同步更新。
- BusyBox crond 执行任务时出现 `nobody: not found`。
- 定时任务因为文件权限或命令路径错误而无法执行。
- crond 没有正确交给 Supervisor 管理。

本文结合实际配置，介绍这些问题的原因及解决方法。

## 一、Docker Compose 配置

以 PHP 7.2.34 的定时任务容器为例：

```yaml
php7234-cron-demo:
  image: registry-vpc.cn-hangzhou.aliyuncs.com/space-qn/web-php-7.2.34:1.0.1
  container_name: php7234-cron-demo
  restart: always
  command:
    ["supervisord", "-n", "-c", "/etc/supervisor/supervisord.conf"]
  volumes:
    # Supervisor 配置
    - ./worker/supervisor:/etc/supervisor/conf.d:ro

    # Crontab 配置
    - ./worker/crontabs:/etc/crontabs:ro

    # Worker 日志
    - /mnt/worker/logs:/var/log/worker:rw

    # PHP CLI 配置
    - ./worker/php-cli.ini:/usr/local/etc/php/conf.d/99-cli-override.ini:ro

    # 应用目录
    - /mnt/www/demo-crontab:/var/www/demo-crontab:ro

    # 允许写入的应用目录
    - /mnt/www/demo-crontab/storage:/var/www/demo-crontab/storage:rw
    - /mnt/www/demo-crontab/bootstrap/cache:/var/www/demo-crontab/bootstrap/cache

  networks:
    - web_internal
```

这里使用 Supervisor 作为容器的主进程，而不是直接运行 crond。

Supervisor 可以统一管理多个后台进程，例如：

- Cron 定时任务进程（`crond`）
- Laravel 队列进程
- 其他后台服务

其中 `-n` 表示 Supervisor 在前台运行，避免主进程退出导致容器停止。

## 二、Docker 单文件挂载不同步的问题

最初可能使用下面的方式挂载 crontab 文件：

```yaml
- ./worker/crontab:/etc/crontabs/root:ro
```

但是在宿主机修改 `./worker/crontab` 后，发现容器内的文件内容没有变化。

### 1. 原因分析

这个问题通常与 Docker 单文件 Bind Mount 的工作机制有关。

部分编辑器（例如 Vim、VS Code，以及一些 SFTP 客户端）保存文件时，并不是直接修改原文件，而是采用原子替换的方式：

1. 创建一个临时文件。
2. 将修改后的内容写入临时文件。
3. 使用重命名操作替换原文件。

这种操作会导致文件的 inode 发生变化。

而 Docker 对单个文件进行 Bind Mount 时，可能仍然引用原来的文件对象。因此，即使宿主机上的文件已经更新，容器内看到的仍然可能是旧内容。

### 2. 验证 inode

在宿主机执行：

```bash
ls -i ./worker/crontab
```

进入容器执行：

```bash
docker exec php7234-cron-demo \
  ls -i /etc/crontabs/root
```

对比两边的 inode 编号，可以辅助判断容器是否仍然引用旧文件。

### 3. 推荐解决方案：改为目录挂载

相比单文件挂载，更推荐直接挂载整个 crontab 目录。

首先调整宿主机目录结构：

```bash
mkdir -p ./worker/crontabs
mv ./worker/crontab ./worker/crontabs/root
```

设置文件属主和权限：

```bash
sudo chown root:root ./worker/crontabs/root
sudo chmod 0600 ./worker/crontabs/root
```

然后修改 Docker Compose：

```yaml
volumes:
  - ./worker/crontabs:/etc/crontabs:ro
```

这样修改后，容器挂载的是整个目录。

当编辑器通过临时文件替换的方式更新 `root` 文件时，容器可以通过目录挂载看到替换后的文件，从而避免常见的单文件挂载 inode 不同步问题。

修改挂载配置后，需要重新创建容器：

```bash
docker compose up -d --force-recreate php7234-cron-demo
```

**注意：** 如果暂时不想调整挂载方式，继续使用原来的单文件挂载，也可以在宿主机替换文件后重启容器，让 Docker 重新建立文件挂载。

## 三、Alpine Linux 的 Crontab 格式问题

另一个常见问题是执行定时任务时出现以下错误：

```text
/bin/ash: nobody: not found
```

这种情况通常是因为使用了带用户名字段的系统级 crontab 格式。

### 1. Debian/Ubuntu 与 Alpine 的区别

不同 Linux 发行版使用的 Cron 实现可能有所不同。

Debian 和 Ubuntu 常见的 `/etc/crontab` 支持六字段格式：

```text
Minute Hour Day Month Weekday User Command
```

而 Alpine Linux 通常使用 BusyBox crond，并采用独立用户 crontab 文件的方式。

例如：

```text
/etc/crontabs/root
```

这种文件使用五个时间字段，后面直接跟执行命令：

```text
Minute Hour Day Month Weekday Command
```

因为 BusyBox crond 已经通过文件名知道任务应该由哪个用户执行，所以不需要再额外指定用户名。

### 2. 错误的写法

例如：

```cron
* * * * * nobody php /var/www/demo-crontab/artisan schedule:run
```

这里多写了一个 `nobody`。

BusyBox crond 会把它当作 Shell 命令执行，最终出现：

```text
/bin/ash: nobody: not found
```

### 3. 正确的写法

如果任务需要使用 root 用户执行，直接删除用户名字段：

```cron
* * * * * /usr/local/bin/php /var/www/demo-crontab/artisan schedule:run >> /var/log/worker/cron.log 2>&1
```

由于当前 crontab 文件是：

```text
/etc/crontabs/root
```

因此任务默认就会以 root 用户身份运行。

### 4. 如果需要使用 nobody 用户执行

如果应用需要使用 `nobody` 用户运行，可以在命令部分显式切换用户：

```cron
* * * * * su -s /bin/sh nobody -c "/usr/local/bin/php /var/www/demo-crontab/artisan schedule:run" >> /var/log/worker/cron.log 2>&1
```

需要确保：

- 系统中存在 `nobody` 用户。
- `nobody` 用户拥有应用所需的目录访问权限。
- `storage` 和 `bootstrap/cache` 等目录允许该用户写入。

## 四、使用 Supervisor 管理 Crond

由于容器使用 Supervisor 作为主进程，因此还需要在 Supervisor 中配置 crond。

在宿主机的 `./worker/supervisor/` 目录下创建配置文件，例如 `crond.ini`：

```ini
[program:crond]
command=/usr/sbin/crond -f -l 2
autostart=true
autorestart=true
priority=10
stdout_logfile=/var/log/worker/crond.log
stderr_logfile=/var/log/worker/crond-error.log
```

配置说明：

- `-f`：让 crond 在前台运行。
- `-l 2`：设置 BusyBox crond 的日志级别。
- `autostart=true`：Supervisor 启动时自动启动 crond。
- `autorestart=true`：crond 异常退出时自动重启。

首先确认容器中的 crond 路径：

```bash
docker exec php7234-cron-demo which crond
```

具体路径需要根据实际镜像确认。

修改 Supervisor 配置后，可以重启容器或重新加载 Supervisor 配置。

查看进程状态：

```bash
docker exec php7234-cron-demo supervisorctl status
```

如果只需要重启 crond：

```bash
docker exec php7234-cron-demo \
  supervisorctl restart crond
```

## 五、常见问题排查

如果定时任务没有正常执行，可以按照以下步骤检查。

### 1. 检查 crond 是否运行

```bash
docker exec php7234-cron-demo ps aux | grep crond
```

### 2. 检查 crontab 内容

```bash
docker exec php7234-cron-demo cat /etc/crontabs/root
```

### 3. 检查文件权限

```bash
docker exec php7234-cron-demo \
  ls -l /etc/crontabs/root
```

Alpine 的 BusyBox crond 对 crontab 文件权限有一定要求，建议使用 root 属主，并设置为 `0600`。

### 4. 检查 PHP 执行路径

Cron 执行时的环境变量比较精简，因此建议使用 PHP 的绝对路径。

```bash
docker exec php7234-cron-demo which php
```

例如：

```text
/usr/local/bin/php
```

然后在 crontab 中使用完整路径，而不是直接使用 `php`。

### 5. 检查应用目录权限

确保执行定时任务的用户可以正常访问：

- Laravel 项目目录。
- `storage` 目录。
- `bootstrap/cache` 目录。
- 应用所需的环境配置文件。

### 6. 查看定时任务日志

```bash
docker exec php7234-cron-demo \
  tail -f /var/log/worker/cron.log
```

也可以查看 Supervisor 管理的进程日志：

```bash
docker exec php7234-cron-demo \
  supervisorctl tail -f crond
```

需要确保日志目录已经创建，并且对应进程拥有日志写入权限。

## 总结

在 Alpine Linux 的 Docker 容器中运行 Cron 定时任务，需要特别注意文件挂载机制、BusyBox crond 的配置格式，以及后台进程的管理方式。

本文主要解决了三个问题：

1. **文件挂载不同步：** 推荐使用目录 Bind Mount，避免单文件挂载遇到 inode 替换问题。
2. **nobody: not found：** Alpine BusyBox crond 使用五字段用户级 crontab 格式，不需要额外指定用户名。
3. **进程管理：** 使用 Supervisor 统一管理 crond 和其他后台进程。

通过以上配置，可以使用独立的 PHP CLI 容器运行 Laravel Scheduler 和队列任务，同时避免将定时任务直接放在 Web 服务容器中运行。