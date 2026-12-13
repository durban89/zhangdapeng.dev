+++
title = "Docker 中运行 LaravelS：用户权限、后台进程与 Nginx 配置排查"
slug = "docker-laravels-deployment-troubleshooting"
date = "2026-12-12T14:00:00+08:00"
lastmod = "2026-12-12T14:00:00+08:00"
description = "记录在 Docker PHP 容器中部署 LaravelS 的完整过程，解决 Composer 文件权限、Swoole 日志权限、后台进程管理、路径不一致以及 Nginx 反向代理问题。"
categories = ["Development"]
tags = ["Docker", "Laravel", "LaravelS", "Swoole", "PHP", "Nginx"]

toc = true

image = "cover.png"
image_alt = "Running LaravelS in Docker with PHP-FPM, Swoole, and Nginx reverse proxy architecture"
+++

# Docker 中运行 LaravelS：用户权限、后台进程与 Nginx 配置排查

在使用 Docker 部署 Laravel 项目时，如果项目代码由宿主机上的独立部署用户（例如 `deploy-user`）拉取，而 PHP、Composer 和 LaravelS 都运行在 Docker 容器内部，就需要特别注意文件所有权、进程运行身份以及容器生命周期。

本文记录一次实际部署过程中遇到的问题，包括：

- Docker 容器内执行 Composer 导致文件权限异常。
- LaravelS 启动时 Swoole 日志文件无法写入。
- Docker 容器与 LaravelS 后台进程之间的生命周期关系。
- LaravelS 配置路径与容器实际目录不一致。
- Swoole 版本与旧配置项不兼容。
- Nginx 请求没有正确转发到 LaravelS。

## 1. Docker 中执行 Composer 的文件权限问题

假设项目通过宿主机上的 `deploy-user` 拉取：

```bash
git pull origin master
```

那么项目文件的所属用户就是 `deploy-user`。

如果直接在 PHP Docker 容器中执行：

```bash
docker exec php-fpm composer install
```

就可能出现文件权限不一致的问题。

### 1.1 为什么会出现权限问题？

主要取决于容器内执行 Composer 的用户。

**情况一：容器以 root 身份运行**

Composer 可以正常执行，但新生成的文件，例如 `vendor/` 和 `composer.lock`，可能归属于宿主机上的 root。

后续 `deploy-user` 再次执行 Git 操作或者清理文件时，就可能遇到：

```text
Permission denied
```

另外，Composer 也会提示不建议使用 root 或超级用户运行。

**情况二：容器以 www-data 身份运行**

如果项目目录属于宿主机的 `deploy-user`，而容器内的 `www-data` 没有对应的写入权限，那么 Composer 可能无法创建 `vendor/` 目录，导致安装失败。

### 1.2 使用 UID/GID 统一用户身份

最直接的解决办法是让容器内执行 Composer 的用户与宿主机上的 `deploy-user` 使用相同的 UID 和 GID。

首先在宿主机查看：

```bash
id deploy-user
```

假设得到：

```text
uid=1001(deploy-user) gid=1001(deploy-user)
```

那么可以使用 Docker 的 `-u` 参数：

```bash
docker exec \
  -u 1001:1001 \
  -w /var/www/html \
  php-fpm \
  composer install --no-dev --optimize-autoloader
```

也可以在启动一次性容器时指定：

```bash
docker run --rm -it \
  -v $(pwd):/app \
  -w /app \
  -u $(id -u deploy-user):$(id -g deploy-user) \
  your-php-image \
  composer install --no-dev --optimize-autoloader
```

如果 Composer 提示无法创建缓存目录，可以指定：

```bash
-e COMPOSER_HOME=/tmp/composer
```

这样生成的项目文件就会与宿主机上的 `deploy-user` 保持一致。

## 2. 在 Docker 中运行 LaravelS

LaravelS 是基于 Swoole 的 Laravel 常驻内存服务。

与普通 PHP-FPM 不同，LaravelS 启动后会持续运行 Worker 进程，因此需要考虑 Docker 容器的生命周期。

### 2.1 Docker 容器为什么不能直接运行后台进程？

例如直接将下面的命令作为 Docker 容器启动命令：

```bash
php artisan laravels start -d
```

`-d` 表示让 LaravelS 以守护进程模式运行。

但 Docker 的容器生命周期取决于容器主进程（PID 1）。

当启动命令执行后：

1. LaravelS 将服务进程转入后台。
2. 原来的启动进程退出。
3. Docker 检测到 PID 1 已经退出。
4. Docker 停止容器，容器内的 LaravelS 进程也会随之终止。

因此，不能简单地让一个已经退出的启动命令作为容器的主进程，同时期望后台服务继续运行。

### 2.2 利用 PHP-FPM 主进程保持容器运行

如果使用的是官方 PHP-FPM 镜像，例如：

```text
php:7.2-fpm
```

它默认会以前台模式运行 PHP-FPM。

这意味着可以让 PHP-FPM 作为 Docker 容器的主进程，同时在容器内部单独启动 LaravelS。

例如：

```bash
docker exec -it php sh
```

进入容器后执行：

```bash
php artisan laravels start -d
```

后续可以正常使用：

```bash
php artisan laravels reload
php artisan laravels restart -d
php artisan laravels stop
```

这样就不需要额外使用 `tail -f /dev/null` 之类的占位命令。

需要注意：PHP-FPM 本身仍然需要正确配置运行用户和日志目录权限。如果直接使用非 root 用户启动 PHP-FPM，还需要确认其运行环境允许正常启动。

## 3. 解决 LaravelS 的日志目录权限问题

实际启动 LaravelS 时，遇到了下面的错误：

```text
open(/var/www/m.demo.cc/storage/logs/swoole-2026-12.log)
failed. Error: Permission denied
```

这是因为 LaravelS 底层的 Swoole 需要在 `storage/logs/` 中创建或写入日志文件，而当前运行用户没有对应的写入权限。

### 3.1 检查宿主机目录权限

在宿主机执行：

```bash
id deploy-user

ls -la /宿主机项目路径/storage/logs
```

确保项目运行时需要写入的目录属于正确的部署用户：

```bash
sudo chown -R deploy-user:deploy-user \
  /宿主机项目路径/storage \
  /宿主机项目路径/bootstrap/cache
```

### 3.2 使用正确的用户启动 LaravelS

通过 `docker exec -u` 指定运行身份：

```bash
sudo docker exec \
  -u 1001:1001 \
  -w /var/www/m.demo.cc \
  php7234-web-qeeniao \
  php artisan laravels start -d
```

如果 PHP 配置中禁用了某些函数，而启动过程需要使用这些函数，也可以像实际排查时一样，通过 `-d` 临时覆盖：

```bash
sudo docker exec \
  -u 1001:1001 \
  -w /var/www/m.demo.cc \
  php7234-web-qeeniao \
  php -d disable_functions="" artisan laravels start -d
```

**不建议直接使用 `chmod -R 777` 作为长期解决方案。**

正确的做法是统一 UID/GID，并根据实际运行情况为 `storage` 和 `bootstrap/cache` 配置合理的读写权限。

## 4. 解决 LaravelS 配置路径不一致的问题

修复权限后，又出现了新的错误：

```text
open(/app/storage/logs/swoole-2026-12.log)
failed. Error: No such file or directory

WARNING Server::set_document_root():
document_root[/app/public] does not exist
```

但实际项目目录是：

```text
/var/www/m.demo.cc
```

这说明 LaravelS 使用的项目根目录与容器实际挂载目录不一致。

### 4.1 检查 LaravelS 配置

重点检查：

- `.env` 中是否存在 `LARAVELS_ROOT`。
- `config/laravels.php` 中是否存在硬编码路径。
- 是否使用了旧版本配置缓存。

正常情况下，相关路径应该根据 Laravel 项目根目录动态生成：

```php
'root_path' => base_path(),
```

PID 文件：

```php
'pid_file' => storage_path('laravels.pid'),
```

日志文件：

```php
'log_file' => storage_path(
    sprintf('logs/swoole-%s.log', date('Y-m'))
),
```

静态资源目录：

```php
'document_root' => base_path('public'),
```

如果项目配置中存在写死的 `/app`，应当改成当前容器中的实际路径，或者使用 Laravel 提供的路径辅助函数。

### 4.2 检查并清理配置缓存

如果之前缓存过旧的配置，修改配置文件后还需要清理缓存：

```bash
sudo docker exec \
  -u 1001:1001 \
  -w /var/www/m.demo.cc \
  php7234-web-qeeniao \
  php artisan config:clear
```

如果确认 `/app` 是当前 LaravelS 运行环境必须使用的路径，也可以考虑在容器内创建软链接：

```bash
sudo docker exec php7234-web-qeeniao \
  ln -s /var/www/m.demo.cc /app
```

不过，优先建议修正项目本身的路径配置，而不是依赖软链接掩盖路径不一致的问题。

## 5. 处理 Swoole 版本不兼容的配置警告

后续启动时，出现了以下警告：

```text
PHP Warning: unsupported option [request_slowlog_timeout]

PHP Warning: unsupported option [request_slowlog_file]

PHP Warning: unsupported option [trace_event_worker]
```

当时的运行环境：

| 组件 | 版本 |
|---|---|
| PHP | 7.2.34 |
| Swoole | 4.8.13 |
| Laravel Framework | 5.2.45 |

这些警告表示当前 Swoole 版本不支持 LaravelS 配置中使用的部分选项。

如果这些配置已经不再被当前 Swoole 版本支持，可以在 `config/laravels.php` 的 `swoole` 配置数组中移除对应选项。

需要注意，这些 Warning 与文件权限错误、路径不存在错误是不同的问题。它们本身不一定会阻止服务启动。

### 5.1 确认 LaravelS 是否启动成功

最终启动日志显示：

```text
LaravelS: PID[287624] is running at 0.0.0.0:5202.
```

这说明 LaravelS 已经成功启动，并监听在：

```text
0.0.0.0:5202
```

此时如果 API 仍然返回业务错误，就应该继续检查 Laravel 自身的日志，而不是继续排查 Docker 容器启动问题。

例如：

```bash
tail -n 100 \
  /var/www/m.demo.cc/storage/logs/laravel.log
```

另外，Docker 中的数据库和 Redis 连接地址也需要注意：

如果 `.env` 中配置：

```env
DB_HOST=127.0.0.1
REDIS_HOST=127.0.0.1
```

那么容器内的 `127.0.0.1` 指向的是当前 PHP 容器自身，而不是宿主机或者其他数据库容器。

需要根据实际网络结构配置正确的连接地址。

## 6. 排查 Nginx 没有转发到 LaravelS 的问题

LaravelS 启动成功后，使用 curl 测试接口时发现返回了 404。

查看 Nginx 访问日志：

```text
180.165.63.109 - - [09/Dec/2026:17:49:55 +0800]
"GET / HTTP/2.0" 404 150 "-" "curl/8.18.0" "-"
rt=0.000 uct="-" uht="-" urt="-"
```

其中：

- `rt`：请求总耗时。
- `uct`：与上游建立连接的耗时。
- `uht`：接收上游响应头的耗时。
- `urt`：接收上游响应的耗时。

这里的上游耗时字段都是 `-`，说明这次请求没有正常进入上游处理流程。

### 6.1 检查 Nginx location 匹配规则

原来的 Nginx 配置中有这样一段：

```nginx
location / {
    try_files $uri $uri/ @laravels;
}

location = / {
    return 404;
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

    proxy_pass http://laravels_demo;
}

upstream laravels_demo {
    server php7234-web-qeeniao:5202;
    keepalive 16;
}
```

问题就在：

```nginx
location = / {
    return 404;
}
```

Nginx 中：

```nginx
location = /
```

表示精确匹配根路径 `/`，其优先级高于普通前缀匹配。

因此，当请求：

```text
https://m.demo.cc/
```

时，会直接命中：

```nginx
location = /
```

然后返回 404，不会进入 `location /`，也不会转发给 LaravelS。

### 6.2 如何解决？

如果原本就是为了屏蔽根路径 `/`，那么可以保留这条规则。

只需要使用实际存在的 API 路由进行测试：

```bash
curl -i https://m.demo.cc/实际API路由
```

如果希望根路径也由 LaravelS 处理，则删除：

```nginx
location = / {
    return 404;
}
```

然后检查并重新加载 Nginx：

```bash
nginx -t

nginx -s reload
```

这样根路径也可以按照普通的 `location /` 规则进行匹配，并通过 `@laravels` 转发到后端。

## 7. 最终部署与排查总结

这次部署过程中遇到的问题实际上分为几个不同的层面：

| 问题 | 原因 | 解决方案 |
|---|---|---|
| Composer 文件权限异常 | 容器与宿主机用户 UID/GID 不一致 | 使用 `docker exec -u` |
| LaravelS 日志无法写入 | `storage/logs` 没有写入权限 | 统一用户身份和目录权限 |
| LaravelS 找不到 `/app` | 项目配置路径与容器实际目录不一致 | 检查路径配置和配置缓存 |
| Swoole 配置警告 | 当前版本不支持部分旧配置项 | 清理不兼容的配置 |
| LaravelS 后台进程退出 | Docker 主进程退出导致容器停止 | 使用 PHP-FPM 等常驻前台主进程 |
| Nginx 返回 404 | 精确匹配 `location = /` 直接返回 404 | 检查 location 匹配规则 |

对于这种宿主机拉取代码、Docker 运行 PHP、LaravelS 提供 API 服务的部署结构，建议遵循以下原则：

1. 宿主机与容器使用相同的 UID/GID 操作项目文件，避免权限混乱。
2. `storage` 和 `bootstrap/cache` 必须具备正确的运行时读写权限。
3. LaravelS 的项目根目录、日志路径和 PID 路径应与容器实际目录保持一致。
4. Docker 容器需要有稳定的前台主进程，不能只依赖已经转入后台的 LaravelS。
5. Nginx 反向代理出现 404 时，先检查 `location` 匹配规则，再判断请求是否真正到达 LaravelS。

**最重要的是将问题分层排查：文件权限、Docker 进程、LaravelS 配置、业务运行状态和 Nginx 代理是不同的问题。不要在服务已经成功启动后，仍然把所有接口异常都归结为 Docker 或 Swoole。**