+++
title = "Docker Compose 中使用 PHP Alpine 部署 Cron 和 Supervisor"
slug = "docker-compose-cron-supervisor-php-alpine-cn"
date = "2026-12-14T14:00:00+08:00"
lastmod = "2026-12-14T14:00:00+08:00"
description = "介绍如何在 Docker Compose 中使用独立 Worker 容器运行 Alpine Cron 和 Supervisor，实现 Laravel 定时任务与队列管理，以及配置热更新。"
tags = ["Docker", "Docker Compose", "PHP", "Alpine Linux", "Supervisor", "Cron", "Laravel"]
categories = ["Development"]

image = "cover.png"
image_alt = "Docker Compose architecture with PHP Alpine containers, Supervisor process management, Cron scheduled tasks, and Laravel queue workers."
+++

# Docker Compose 中使用 PHP Alpine 部署 Cron 和 Supervisor

在使用 Docker Compose 部署多个 Laravel 项目时，除了 PHP-FPM 处理 Web 请求之外，通常还需要运行定时任务和后台队列。

如果将 Cron 和 Supervisor 直接放在 PHP-FPM 容器中，会导致 Web 服务与后台任务耦合。修改定时任务或队列配置时，也可能需要重启整个 PHP 容器。

更合理的方案是使用独立的 Worker 容器，复用现有 PHP 镜像，并通过 Supervisor 同时管理 Cron 和 Laravel 队列进程。

这种方案有几个优点：

- Cron 和队列进程与 PHP-FPM 完全分离。
- 多个项目可以共用一个 Worker 容器。
- 每个项目可以独立维护自己的 Supervisor 配置。
- 修改 Cron 或 Supervisor 配置时，不需要重启 Web 容器。
- PHP CLI 可以使用独立配置，不影响 PHP-FPM 的安全设置。

下面以 PHP 7.2.34 Alpine 镜像为例，介绍完整的部署过程。

## 1. 创建独立的 Worker 容器

假设当前 Docker Compose 已经有一个 PHP-FPM 服务：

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

不建议直接在这个容器中运行 Cron 和队列，而是使用相同的镜像新增一个 Worker 服务。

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

    # PHP CLI 独立配置
    - ./worker/php-cli.ini:/usr/local/etc/php/php-cli.ini:ro

    # 项目目录
    - /mnt/www/demo-crontab:/var/www/demo-crontab:ro
    - /mnt/www/demo-crontab/storage:/var/www/demo-crontab/storage:rw
    - /mnt/www/demo-crontab/bootstrap/cache:/var/www/demo-crontab/bootstrap/cache:rw

  networks:
    - web_internal
```

这里最重要的是启动命令：

```bash
supervisord -n -c /etc/supervisor/supervisord.conf
```

其中：

- `-n`：让 Supervisor 在前台运行。
- `-c`：指定 Supervisor 配置文件。

这样 Supervisor 就会作为容器的主进程运行，负责管理内部的 Cron 和所有队列进程。

Web 容器和 Worker 容器虽然使用相同的镜像，但进程和文件系统相互独立。

启动或更新 Worker 容器，不需要重启 PHP-FPM。

## 2. 复用 Alpine 镜像中已有的 Cron

当前 PHP 镜像使用的是：

```dockerfile
FROM php:7.2.34-fpm-alpine3.12
```

从原来的 Dockerfile 可以看到：

```dockerfile
COPY crontab /etc/crontabs/root

RUN chmod 0600 /etc/crontabs/root \
    && touch /var/log/cron.log
```

说明这个镜像已经按照 Alpine 的 BusyBox Cron 目录结构进行了配置。

需要注意，Alpine Linux 中的 Cron 守护进程名称是 `crond`，而不是 Debian 或 Ubuntu 中常见的 `cron`。

可以通过以下命令确认：

```bash
which crond
```

或者：

```bash
ls -l /usr/sbin/crond
```

如果已经存在，就不需要额外安装 Cron。

## 3. 使用 Supervisor 管理 Cron

首先创建目录：

```text
worker/
├── crontab
├── php-cli.ini
├── logs/
└── supervisor/
    └── crond.ini
```

创建 `worker/supervisor/crond.ini`：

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

主要参数说明：

- `-d 8`：开启 Cron 调试日志。
- `autostart=true`：Supervisor 启动时自动启动 Cron。
- `autorestart=true`：Cron 异常退出时自动重启。
- `user=root`：Cron 守护进程以 root 身份运行。
- `redirect_stderr=true`：将标准错误合并到标准输出日志中。

这里不需要同时配置 `stdout_logfile` 和 `stderr_logfile`，使用一个固定日志文件即可。

## 4. 配置 Alpine Crontab

Alpine 的 Crontab 格式与 Debian、Ubuntu 不同。

对于 `/etc/crontabs/root`，不需要额外指定执行用户。

例如，`worker/crontab`：

```cron
* * * * * su -s /bin/sh nobody -c "/usr/local/bin/php /var/www/demo-crontab/artisan schedule:run" >> /var/log/worker/cron.log 2>&1
```

这条配置表示每分钟执行一次 Laravel 的计划任务。

其中：

```bash
su -s /bin/sh nobody -c "..."
```

表示将实际的 PHP 命令切换到 `nobody` 用户执行。

这样做的好处是可以让 Laravel 定时任务与使用 `nobody` 运行的队列进程保持一致，避免不同用户同时写入 storage 目录时出现权限冲突。

宿主机上的 Crontab 文件需要设置正确的属主和权限：

```bash
sudo chown root:root /mnt/worker/crontab
sudo chmod 600 /mnt/worker/crontab
```

进入容器检查实际挂载情况：

```bash
docker exec php7234-cron-demo ls -l /etc/crontabs/root
```

预期结果：

```text
-rw------- 1 root root
```

需要注意，应该以容器内部看到的文件属主和权限为准，而不只是检查宿主机上的文件。

## 5. 通过软链接管理各项目的 Supervisor 配置

在多项目环境中，每个项目可能都有自己独立的 Supervisor 配置。

例如：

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

不需要将这些配置文件复制到统一目录，可以通过软链接的方式集中管理。

因为当前镜像的 Supervisor 主配置已经包含：

```ini
[include]
files = conf.d/*.ini
```

所以不需要修改原有的 `supervisord.conf`。

直接在宿主机执行：

```bash
ln -s /var/www/demo-crontab/supervisor/queue.ini \
  ./worker/supervisor/demo-queue.ini
```

其他项目也可以使用相同的方式：

```bash
ln -s /var/www/ikoudai/supervisor/worker.ini \
  ./worker/supervisor/ikoudai-worker.ini
```

**这里有一个非常重要的细节：软链接的目标路径应该使用容器内部路径，而不是宿主机路径。**

例如：

```bash
ln -s /var/www/demo-crontab/supervisor/queue.ini \
  ./worker/supervisor/demo-queue.ini
```

因为 Docker Compose 已经将宿主机项目目录映射到了容器的：

```text
/var/www/demo-crontab
```

所以 Supervisor 就可以通过这个路径读取项目中的配置。

宿主机执行 `ls -l` 时，软链接可能显示为断链，这是正常的，因为宿主机本身并不存在 `/var/www` 目录。

只要目标路径在容器内部真实存在，就可以正常使用。

另外，软链接的文件名必须以 `.ini` 结尾，因为 Supervisor 的配置只匹配：

```ini
files = conf.d/*.ini
```

可以通过以下命令检查：

```bash
docker exec php7234-cron-demo \
  cat /etc/supervisor/conf.d/demo-queue.ini
```

如果能够正常读取配置内容，就说明软链接已经生效。

## 6. 配置 Laravel 队列进程

每个项目的 Supervisor 配置可以继续保留在各自的 Git 仓库中。

例如：

`supervisor/queue.ini`：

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

这里有几个需要注意的地方：

1. Artisan 路径应该使用容器内部的项目路径。
2. `storage` 目录必须具有写入权限。
3. `user` 应该根据实际目录权限选择。
4. `numprocs` 用于控制队列进程数量。
5. 日志可以统一写入项目自己的 storage 目录。

项目迁移到 Worker 容器，并不意味着需要修改 Laravel 源代码。

只需要保证容器内部路径和 Docker 挂载路径一致即可。

## 7. 分离 PHP CLI 与 PHP-FPM 配置

原来的 PHP 镜像在 `php.ini` 中禁用了部分函数：

```ini
disable_functions = exec,passthru,shell_exec,system,popen,pcntl_exec
```

部分后台任务可能依赖进程执行相关函数，因此需要为 CLI 提供独立配置。

新建 `worker/php-cli.ini`：

```ini
disable_functions =
```

在 Docker Compose 中挂载：

```yaml
- ./worker/php-cli.ini:/usr/local/etc/php/php-cli.ini:ro
```

PHP 支持针对不同 SAPI 使用独立配置文件，这样可以将 CLI 与 PHP-FPM 的配置分开。

原来的 Web 容器没有挂载这个文件，因此不会受到影响，原有的 PHP-FPM 安全限制仍然保留。

可以通过以下命令检查 CLI 实际加载的配置：

```bash
docker exec php7234-cron-demo php -i | grep disable_functions
```

如果需要确认 Web 端的限制，也应该单独检查 PHP-FPM 的有效配置。

## 8. 配置热更新，不重启 Web 容器

独立 Worker 容器最大的优势，就是可以分别管理 Cron 和 Supervisor 进程。

### 修改 Cron 配置

修改宿主机上的 `worker/crontab` 后，只需要重启容器内部的 crond：

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf restart crond
```

不需要重启整个 Worker 容器，更不会影响 PHP-FPM。

### 新增或修改 Supervisor 配置

当项目增加新的 `.ini` 文件，或者修改已有配置后，执行：

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf reread

docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf update
```

其中：

- `reread`：重新扫描配置目录，识别配置变化。
- `update`：应用配置变化，启动或停止对应的进程组。

### 只重启某一个队列

如果只是某个队列需要重新启动，可以指定进程组：

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf restart demo_default:*
```

其他队列和 Cron 不会因此重启。

### 修改了 Docker Compose 配置

如果修改的是容器本身的配置，例如 volumes 或 ulimits，则需要重新应用 Worker 服务：

```bash
docker compose up -d --no-deps php7234-cron-demo
```

这样只会处理 Worker 服务，不需要重启 Web 服务。

## 9. 常见问题排查

### 9.1 Supervisor 提示 too many open files

如果日志出现：

```text
spawnerr: too many open files to spawn
```

通常说明 Worker 容器的文件描述符限制不足。

当一个容器中运行几十个甚至上百个队列进程时，默认限制可能不够。

需要在 Worker 服务中添加：

```yaml
ulimits:
  nofile:
    soft: 65535
    hard: 65535
```

然后重新创建 Worker 容器：

```bash
docker compose up -d --no-deps php7234-cron-demo
```

如果运行了大量 PHP 常驻进程，还需要关注内存占用：

```bash
docker stats php7234-cron-demo
```

### 9.2 Supervisor 提示 EROFS

如果出现：

```text
unknown error making dispatchers: EROFS
```

说明 Supervisor 尝试写入的文件系统是只读的。

一种常见情况是整个项目目录只读挂载：

```yaml
- /mnt/www/demo-crontab:/var/www/demo-crontab:ro
```

但是没有单独设置 storage 和 bootstrap/cache 的可写挂载。

需要补充：

```yaml
- /mnt/www/demo-crontab/storage:/var/www/demo-crontab/storage:rw
- /mnt/www/demo-crontab/bootstrap/cache:/var/www/demo-crontab/bootstrap/cache:rw
```

这样既可以保证项目代码只读，也能让 Laravel 正常写入日志、缓存和运行时文件。

### 9.3 Supervisor 进程进入 FATAL

如果某个队列进程进入 `FATAL` 状态，可以先查看所有进程：

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf status
```

然后查看具体队列的日志：

```bash
docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf tail demo_default
```

常见原因包括：

- Artisan 路径错误。
- 项目目录没有正确挂载。
- storage 目录没有写入权限。
- MySQL 或 Redis 无法连接。
- PHP CLI 配置存在问题。

也可以进入容器手动执行队列命令，直接观察 PHP 输出的错误信息。

### 9.4 Crontab 没有执行

首先检查容器内部的 Crontab 文件：

```bash
docker exec php7234-cron-demo cat /etc/crontabs/root

docker exec php7234-cron-demo ls -l /etc/crontabs/root
```

需要确认：

- 文件不是空文件。
- 使用 Alpine 的五个时间字段格式。
- 没有额外添加执行用户名。
- 文件属主为 root。
- 文件权限为 `0600`。
- 换行符使用 LF。
- 修改配置后已经重启 crond。

另外需要区分 Cron 守护进程日志和定时任务自身的日志。

例如，Crontab 中配置了：

```bash
>> /var/log/worker/cron.log 2>&1
```

那么 PHP 定时任务的输出就会进入 `cron.log`，而不是 Supervisor 的 Cron 日志文件。

### 9.5 Supervisor 找不到 Socket

如果直接执行：

```bash
supervisorctl status
```

出现：

```text
unix:///run/supervisord.sock no such file
```

说明 Supervisor 的 Socket 路径与 supervisorctl 默认使用的路径不一致。

当前镜像的 Dockerfile 中已经将 Socket 配置为：

```text
/var/run/supervisor.sock
```

因此，执行 supervisorctl 时需要指定主配置文件：

```bash
supervisorctl -c /etc/supervisor/supervisord.conf status
```

后续执行 `reread`、`update` 和 `restart` 时，也应该保持相同的参数。

## 10. 使用 nobody 管理 Laravel 目录权限

如果 Laravel 队列使用 `nobody` 用户运行，那么可以让项目运行目录的属主与它保持一致。

在 Alpine Linux 中，`nobody` 通常对应：

```text
65534:65534
```

可以在宿主机上执行：

```bash
sudo chown -R 65534:65534 /mnt/www/demo-crontab/storage/
sudo chmod -R 775 /mnt/www/demo-crontab/storage/
```

如果 `bootstrap/cache` 也需要由应用写入，可以同步调整：

```bash
sudo chown -R 65534:65534 /mnt/www/demo-crontab/bootstrap/cache/
sudo chmod -R 775 /mnt/www/demo-crontab/bootstrap/cache/
```

这样，使用 `nobody` 运行的队列进程就可以正常创建和修改文件，不需要将所有后台进程都提升为 root。

相比直接使用 `chmod 777`，通过正确设置目录属主和权限组更加合理。

为了保持一致，建议 Laravel 定时任务也使用 `nobody` 执行：

```cron
* * * * * su -s /bin/sh nobody -c "/usr/local/bin/php /var/www/demo-crontab/artisan schedule:run" >> /var/log/worker/cron.log 2>&1
```

需要注意，Cron 守护进程本身仍然可以使用 root 运行，以便正常读取 `/etc/crontabs/root`。

## 11. 理解 Laravel Schedule 锁文件

在运行 Laravel 定时任务时，可能会看到类似下面的文件：

```text
storage/framework/schedule-74fd8268da95148d28552dcea52bfb9cc3c1f6e9
```

这些文件与 Laravel 定时任务执行过程中的临时标记和后台任务管理有关。

例如，后台任务可能产生类似下面的日志：

```text
Running scheduled command:
(touch /var/www/demo-crontab/storage/framework/schedule-xxx;
'/usr/local/bin/php' 'artisan' activity:kdhz-update-alipay-order;
rm /var/www/demo-crontab/storage/framework/schedule-xxx) > '/dev/null' 2>&1 &
```

执行过程如下：

1. Laravel 创建一个临时标记文件。
2. 在后台启动对应的定时任务。
3. PHP 命令独立执行。
4. 任务执行结束后，Laravel 删除对应的标记文件。

因此，刚刚创建的 `schedule-xxx` 文件不一定代表异常。

如果文件长时间没有消失，才需要进一步排查。

可以通过以下命令检查对应的 Artisan 进程：

```bash
ps aux | grep artisan
```

还需要注意，如果定时任务由 root 执行，那么生成的临时文件也会属于 root，即使其他队列进程使用的是 `nobody`。

因此，让定时任务和队列进程使用一致的运行用户，可以减少 storage 目录的权限冲突。

## 总结

通过 Docker Compose 创建独立的 Worker 容器，可以很好地解决 Laravel 定时任务和后台队列与 PHP-FPM 耦合的问题。

推荐的架构如下：

- Web 容器只负责运行 PHP-FPM。
- Worker 容器以 Supervisor 作为主进程。
- Alpine 自带的 `crond` 由 Supervisor 管理。
- Laravel 队列进程由 Supervisor 管理。
- 每个项目在自己的 Git 仓库中维护 Supervisor 配置。
- 通过宿主机软链接将各项目配置集中到 Supervisor 配置目录。
- 项目代码使用只读挂载，storage 和 bootstrap/cache 使用可写挂载。
- PHP CLI 配置与 PHP-FPM 配置分离。

最重要的是，Cron 和队列进程都可以独立更新，不需要重启 Web 容器。

对于同时运行多个 Laravel 项目的环境，这种方式能够让后台任务的部署、管理和故障排查更加清晰。