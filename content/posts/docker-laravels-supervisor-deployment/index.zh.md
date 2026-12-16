+++
title = "Docker 中使用 Supervisor 管理 LaravelS：部署与故障排查"
slug = "docker-laravels-supervisor-deployment"
date = 2026-12-16T14:30:00+08:00
lastmod = 2026-12-16T14:30:00+08:00
description = "记录在 Docker 环境中部署 LaravelS 的过程，介绍 Supervisor 进程管理、Nginx 容器网络、Swoole 端口冲突、目录权限以及平滑重载等问题的排查方法。"
categories = ["Development", "Docker", "Laravel", "PHP"]
tags = ["Docker", "Docker Compose", "LaravelS", "Swoole", "Supervisor", "Nginx", "PHP"]
draft = false

toc = true

image = "cover.png"
image_alt = "Docker LaravelS deployment with Supervisor, Nginx, Swoole, container networking, and process management."
+++

# Docker 中使用 Supervisor 管理 LaravelS：部署与故障排查

在 Docker 环境中运行 Laravel 项目时，可以使用 LaravelS 和 Swoole 提高应用的请求处理能力。

与传统的 PHP-FPM 不同，LaravelS 需要长期运行一个 Swoole 服务进程。为了让服务在容器重启或进程异常退出后能够自动恢复，可以使用 Supervisor 管理 LaravelS。

本文记录一次实际部署过程，涉及 Docker 容器网络、LaravelS 启动、Supervisor 配置、文件权限、端口占用以及进程重启等问题。

## 1. 运行环境

本次部署使用的环境如下：

| 组件 | 版本或说明 |
| --- | --- |
| PHP | 7.2.34 |
| Swoole | 4.8.13 |
| Laravel Framework | 5.2.45 |
| LaravelS | hhxsv5/laravel-s |
| 进程管理 | Supervisor |
| 容器环境 | Docker |
| 服务监听端口 | 5202 |

项目运行在 Docker 容器中，涉及两个 PHP 容器：

- `php7234-web-demo`
- `php7234-cron-demo`

Nginx 通过 Docker 内部网络访问 PHP 容器，不需要将 LaravelS 的 5202 端口直接暴露到公网。

## 2. 测试 LaravelS 是否能够正常启动

首先使用 Docker 启动一个临时容器，挂载 Laravel 项目目录，并在项目目录中执行 LaravelS：

```bash
sudo docker run --rm -it \
  -v /mnt/www/m.demo.cc:/var/www/m.demo.cc \
  -w /var/www/m.demo.cc \
  -u $(id -u deploy-user):$(id -g deploy-user) \
  registry-vpc.cn-hangzhou.aliyuncs.com/demo/web-php-7.2.34:1.0.1 \
  php -d disable_functions="" artisan laravels start
```

启动后可以看到 PHP、Swoole 和 Laravel Framework 的版本信息：

```text
+-------------------+---------+
| Component         | Version |
+-------------------+---------+
| PHP               | 7.2.34  |
| Swoole            | 4.8.13  |
| Laravel Framework | 5.2.45 |
+-------------------+---------+
```

如果最后出现：

```text
LaravelS: PID[12] is running at 0.0.0.0:5202.
```

说明 LaravelS 已经成功启动，并监听了 5202 端口。

### 2.1 处理 Swoole 不支持的配置项

启动过程中还出现了以下警告：

```text
unsupported option [request_slowlog_timeout]
unsupported option [request_slowlog_file]
unsupported option [trace_event_worker]
```

这是因为当前使用的是 Swoole 4.8.13，而项目中的 `config/laravels.php` 仍然包含当前版本不支持的配置项。

可以检查 `swoole` 配置数组，将不支持的配置注释或删除：

```php
'swoole' => [
    // ...

    // 当前 Swoole 版本不支持这些配置时，注释或删除
    // 'request_slowlog_timeout' => 2,
    // 'request_slowlog_file' => storage_path('logs/slow.log'),
    // 'trace_event_worker' => true,
],
```

这些警告不一定会阻止 LaravelS 启动，但应根据实际使用的 Swoole 版本检查配置，避免遗留无效参数。

## 3. 理解 Nginx 与 Docker 容器之间的网络关系

LaravelS 启动成功后，访问网站仍然出现了 Nginx 的连接错误：

```text
connect() failed (111: Connection refused)
while connecting to upstream
```

日志中的上游地址为：

```text
http://172.18.0.3:5202
```

检查 Nginx 配置后，发现实际使用的是容器名称：

```nginx
upstream laravels_demo {
    server php7234-web-demo:5202 weight=5 max_fails=3 fail_timeout=30s;
    keepalive 16;
}
```

Nginx 通过 `php7234-web-demo` 访问 LaravelS。

问题在于，之前执行的 `docker run --rm -it` 创建的是一个独立的临时容器。即使 LaravelS 在这个临时容器中成功启动，也不代表 Nginx 所连接的 `php7234-web-demo` 容器中已经有服务监听 5202 端口。

因此，需要区分以下两个概念：

- 容器中成功启动 LaravelS。
- Nginx 所连接的目标容器中成功启动 LaravelS。

两者不是一回事。

### 3.1 检查 Nginx 配置

Nginx 的反向代理配置如下：

```nginx
location / {
    try_files $uri $uri/ @laravels;
}

location @laravels {
    proxy_http_version 1.1;
    proxy_connect_timeout 60s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;

    proxy_set_header Connection "";
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Host $host;
    proxy_set_header SCHEME "https";

    proxy_pass http://laravels_demo;
    proxy_redirect default;
}

upstream laravels_demo {
    server php7234-web-demo:5202 weight=5 max_fails=3 fail_timeout=30s;
    keepalive 16;
}
```

其中，`proxy_pass` 将请求转发给 `laravels_demo`，最终连接到 `php7234-web-demo:5202`。

如果决定将 LaravelS 部署到另一个容器，例如 `php7234-cron-demo`，那么就必须同步修改 Nginx upstream：

```nginx
upstream laravels_demo {
    server php7234-cron-demo:5202;
    keepalive 16;
}
```

前提是两个容器已经加入同一个 Docker 网络，并且目标容器确实在监听 5202 端口。

## 4. 使用 Supervisor 管理 LaravelS

手动启动 LaravelS 可以用于测试，但不适合长期管理生产环境中的服务。

如果容器重启，手动启动的 LaravelS 进程不会自动恢复。因此，可以使用 Supervisor 管理 LaravelS 的生命周期。

这里需要特别注意：**LaravelS 必须以前台模式运行，由 Supervisor 负责管理进程。**

### 4.1 关闭 LaravelS 守护进程模式

修改项目中的 `config/laravels.php`：

```php
'swoole' => [
    // ...

    'daemonize' => env('LARAVELS_DAEMONIZE', true),
],
```

在项目 `.env` 中设置：

```env
LARAVELS_DAEMONIZE=false
```

这样 LaravelS 就不会自行转入后台，而是以前台进程运行。

如果 LaravelS 自己进入后台，Supervisor 可能检测到启动命令已经退出，进而不断尝试重新启动。

### 4.2 创建 Supervisor 配置文件

在 Supervisor 的配置目录中创建一个配置文件，例如：

```text
/etc/supervisor/conf.d/m.demo.cc-laravels.ini
```

配置内容：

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

几个重要配置的作用：

| 配置 | 作用 |
| --- | --- |
| `directory` | 指定 Laravel 项目目录 |
| `command` | 指定 LaravelS 启动命令 |
| `user` | 指定运行 LaravelS 的用户 |
| `autostart` | Supervisor 启动时自动启动服务 |
| `autorestart` | 进程异常退出时自动尝试重启 |
| `startsecs` | 进程至少运行指定时间才被认为启动成功 |
| `stopsignal` | 停止进程时发送的信号 |
| `stopwaitsecs` | 等待进程退出的最长时间 |
| `stopasgroup` | 停止时向整个进程组发送信号 |
| `killasgroup` | 超时强制终止时处理整个进程组 |
| `stdout_logfile` | 指定标准输出日志文件 |

**特别注意 `stopasgroup` 和 `killasgroup`。**

LaravelS 基于 Swoole 运行，启动后会产生 Master、Manager 和 Worker 等子进程。

如果 Supervisor 停止服务时只处理父进程，可能留下仍然运行的子进程，继续占用监听端口。

这两个配置可以帮助 Supervisor 一并管理进程组，降低残留子进程导致端口冲突的风险。

另外，`/usr/local/bin/php` 和 `nobody` 需要根据实际容器环境确认：

```bash
sudo docker exec php7234-cron-demo which php
sudo docker exec php7234-cron-demo id nobody
```

如果 PHP 路径不同，应相应修改 `command`。

## 5. 处理 Supervisor 日志目录不存在的问题

加载配置时出现：

```text
ERROR: CANT_REREAD:
The directory named as part of the path
/var/www/m.demo.cc/storage/logs/supervisor-laravels.log
does not exist
```

这里不需要提前创建日志文件，但必须保证日志文件所在的父目录存在。

Supervisor 可以自动创建日志文件，却不会自动创建不存在的父级目录。

首先在宿主机检查并创建目录：

```bash
sudo mkdir -p /mnt/www/m.demo.cc/storage/logs
```

然后检查容器内是否能够看到对应目录：

```bash
sudo docker exec php7234-cron-demo \
  ls -ld /var/www/m.demo.cc/storage/logs
```

如果提示 `No such file or directory`，需要检查 Docker Compose 是否为该容器挂载了项目目录。

例如：

```yaml
volumes:
  - /mnt/www/m.demo.cc:/var/www/m.demo.cc
```

如果项目目录没有挂载进去，Supervisor 自然也无法访问对应的日志目录。

## 6. 处理目录权限问题

在切换 Supervisor 的运行用户后，还需要检查 Laravel 项目的目录权限。

LaravelS 和 Laravel 运行时需要写入以下目录：

```text
storage/
bootstrap/cache/
```

此外，还可能需要写入：

```text
storage/laravels.pid
storage/logs/
```

如果 Supervisor 使用 `nobody` 运行，而这些目录属于 `deploy-user`，就可能出现：

```text
Permission denied
```

可以先检查容器内用户的 UID 和 GID：

```bash
sudo docker exec php7234-cron-demo id nobody
```

再根据实际 UID 和 GID，在宿主机检查对应目录：

```bash
ls -ld /mnt/www/m.demo.cc/storage
ls -ld /mnt/www/m.demo.cc/bootstrap/cache
```

如果确实是属主不匹配，可以根据实际容器用户调整目录属主：

```bash
sudo chown -R <UID>:<GID> \
  /mnt/www/m.demo.cc/storage \
  /mnt/www/m.demo.cc/bootstrap/cache
```

这里需要注意，Docker 的 bind mount 权限最终取决于文件系统中的数字 UID 和 GID，而不是容器内用户名是否相同。

不要为了方便直接将整个项目目录设置为 `777`，也不要随意放宽 `.env` 的读取权限。`.env` 中包含数据库密码等敏感配置，应通过合理的用户组、目录权限或 ACL 保证运行用户能够读取必要配置，同时避免不必要的访问权限。

## 7. 处理 5202 端口被占用的问题

在 Supervisor 启动过程中，日志出现：

```text
PHP Fatal error: Uncaught Swoole\Exception:
failed to listen server port[0.0.0.0:5202],
Error: Address in use[98]
```

说明当前容器的 5202 端口已经被其他进程占用。

这也解释了为什么 Supervisor 有时能够正常启动，而后续执行重启时却出现 `spawn error`。

### 7.1 为什么使用 ps aux 不容易找到进程？

最初使用以下命令检查：

```bash
sudo docker exec php7234-cron-demo ps aux | grep laravels
```

没有找到对应进程。

原因是 Swoole 启动后可能修改进程名称，单纯通过 `laravels` 关键词过滤不一定能够找到所有相关进程。

另外，宿主机与容器可能处于不同的网络命名空间，应该在实际运行 LaravelS 的容器内部检查端口。

### 7.2 通过 /proc/net/tcp 查找监听端口

如果容器内没有安装 `ss` 或 `lsof`，可以通过 Linux 的 `/proc` 文件系统定位监听端口。

5202 转换为十六进制是：

```text
5202 = 0x1452
```

TCP 状态 `0A` 表示 LISTEN。

因此，可以在容器内查找 5202 端口对应的 socket inode：

```bash
sudo docker exec php7234-cron-demo sh -c '
  inode=$(awk "$2 ~ /:1452$/ && $4 == \"0A\" {print $10}" \
    /proc/net/tcp /proc/net/tcp6 2>/dev/null)

  [ -n "$inode" ] &&
  ls -l /proc/[0-9]*/fd/* 2>/dev/null |
  grep "socket:[$inode]" |
  awk -F/ "{print \$3}" |
  sort -u |
  xargs -r ps -fp
'
```

这条命令的基本思路是：

1. 从 `/proc/net/tcp` 和 `/proc/net/tcp6` 中查找 5202 端口。
2. 只筛选处于 LISTEN 状态的 TCP 连接。
3. 获取对应 socket inode。
4. 遍历 `/proc` 中的进程文件描述符。
5. 根据 socket inode 找到关联进程。

如果没有任何输出，说明这次查询没有找到对应的监听 socket。

如果找到进程，应先确认它是否属于当前 LaravelS 服务，再决定如何处理。不要在共享容器中盲目结束所有 PHP 进程。

## 8. 解决 Supervisor restart 出现 spawn error

当 LaravelS 已经通过 Supervisor 启动后，执行：

```bash
sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf \
  restart m-demo-laravels
```

出现：

```text
m-demo-laravels: stopped
m-demo-laravels: ERROR (spawn error)
```

结合此前的端口占用日志，需要重点检查旧的 Swoole 进程是否已经完全退出。

LaravelS 并不是单个简单的 PHP 进程。停止 Master 后，如果其他子进程仍然存活，就可能继续占用 5202 端口，导致新进程无法绑定端口。

因此，Supervisor 配置中应包含：

```ini
stopsignal=TERM
stopwaitsecs=10
stopasgroup=true
killasgroup=true
```

修改配置后重新加载：

```bash
sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf reread

sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf update
```

如果仍然出现端口冲突，应先定位并处理残留进程，再启动服务。

不要将 `kill -9` 当作日常重启方式。它不会给进程正常处理退出信号的机会，只有在确认进程无法正常退出且已经定位具体 PID 时，才考虑强制结束。

## 9. LaravelS reload 与 Supervisor 有什么区别？

在部署过程中，一个容易产生疑问的问题是：

既然可以执行：

```bash
php artisan laravels reload
```

为什么还需要 Supervisor？

实际上，两者解决的是不同的问题。

### 9.1 LaravelS reload：平滑重载 Worker

执行：

```bash
php artisan laravels reload
```

LaravelS 会通知正在运行的服务进程重载 Worker，使修改后的业务代码能够被新的 Worker 加载。

它主要用于日常代码发布。

但是，`reload` 有一个前提：LaravelS 的 Master 主进程必须仍然正常运行。

如果出现以下情况：

- LaravelS 主进程已经崩溃。
- 容器重启导致 LaravelS 进程退出。
- PID 文件不存在。
- 服务已经停止。

此时执行 `reload` 并不能从零启动 LaravelS。

### 9.2 Supervisor：负责进程启动与异常恢复

Supervisor 负责管理 LaravelS 进程的生命周期：

- Supervisor 启动时，根据 `autostart=true` 启动 LaravelS。
- LaravelS 异常退出时，根据 `autorestart=true` 尝试重新启动。
- 通过 `supervisorctl` 查看、停止和管理服务。
- 配合容器的启动流程，在容器启动时恢复受管理的服务。

需要注意，Supervisor 本身也必须在容器启动时运行。仅仅在容器中安装 Supervisor，并不意味着容器重启后它会自动启动。

### 9.3 推荐的日常使用方式

两者可以配合使用：

| 场景 | 使用方式 |
| --- | --- |
| 修改业务 PHP 代码 | `php artisan laravels reload` |
| LaravelS 主进程异常退出 | Supervisor 自动恢复 |
| Docker 容器重启 | 容器启动 Supervisor，再由 Supervisor 启动 LaravelS |
| 修改 Swoole 或 LaravelS 启动配置 | 通过 Supervisor 管理服务重新启动 |
| 检查服务运行状态 | `supervisorctl status` |

因此，LaravelS 的 `reload` 不能替代 Supervisor。前者负责运行期间的平滑重载，后者负责进程的启动、监控和恢复。

## 10. 最终启动与验证

完成配置和权限调整后，使用 Supervisor 启动 LaravelS：

```bash
sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf \
  start m-demo-laravels
```

返回：

```text
m-demo-laravels: started
```

再检查运行状态：

```bash
sudo docker exec php7234-cron-demo \
  supervisorctl -c /etc/supervisor/supervisord.conf \
  status m-demo-laravels
```

最终输出：

```text
m-demo-laravels RUNNING pid 4374, uptime 0:00:08
```

这表示 LaravelS 已经成功启动，并由 Supervisor 管理。

还需要从实际的 Nginx 入口测试网站，确认 Nginx upstream 指向的容器名称和端口正确，避免只验证 Supervisor 状态而遗漏容器网络问题。

## 总结

这次部署过程中遇到的问题，主要集中在 Docker 容器网络、Supervisor 进程管理和 Swoole 端口占用三个方面。

几个关键点值得注意：

1. **确认服务运行在哪个容器中。** Nginx upstream 指向哪个容器，LaravelS 就必须在对应容器中运行，或者同步修改 upstream。
2. **使用 Supervisor 管理长期运行的 LaravelS。** 必须关闭 LaravelS 自身的守护进程模式，让 Supervisor 管理前台进程。
3. **正确处理 Swoole 子进程。** 使用 `stopasgroup` 和 `killasgroup`，降低停止服务后残留 Worker 占用端口的风险。
4. **检查运行用户和目录权限。** `storage`、`bootstrap/cache` 以及日志目录必须允许实际运行用户访问。
5. **区分 reload 与 restart。** 日常代码更新可以使用 LaravelS 的 `reload`，进程退出后的恢复则由 Supervisor 负责。

最终将 LaravelS 部署到 `php7234-cron-demo` 容器中，并通过 Supervisor 成功启动。服务状态显示为 `RUNNING`，解决了此前的启动和进程管理问题。