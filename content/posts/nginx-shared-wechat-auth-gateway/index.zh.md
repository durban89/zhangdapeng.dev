+++
title = "使用 Nginx、PHP 和 Redis 实现多网站统一前置认证"
slug = "nginx-wechat-auth-gateway"
date = 2026-12-11T10:00:00+08:00
lastmod = 2026-12-11T10:00:00+08:00
description = "通过 Nginx auth_request、PHP、Redis 和微信动态验证码，实现多个网站的统一前置认证与共享登录状态。"
categories = ["Development"]
tags = ["Nginx", "PHP", "Redis", "统一认证", "安全", "微信"]
draft = false

toc = true

image = "cover.png"
image_alt = "Nginx shared authentication gateway architecture connecting multiple websites with PHP authentication and Redis"
+++

## 前言

当服务器上运行着多个网站，并且这些网站都需要进行统一身份认证时，如果在每个项目中单独实现登录验证，不仅会产生重复代码，也会增加后续维护成本。

例如，服务器上有以下几个管理系统：

- `crm.example.com`
- `backend.example.com`
- `mantis.example.com`
- `tlink.example.com`

这些网站都需要在用户访问之前进行身份验证。

如果直接在每个 PHP 项目中引入同一份认证文件，虽然可以实现功能，但仍然需要修改每个项目的代码。

更好的方式是将认证逻辑放在 Nginx 入口层，通过统一的认证服务完成身份验证。

本文介绍如何使用以下组件实现多个网站的统一前置认证：

- **Nginx**：负责接收请求和拦截访问。
- **auth_request**：将请求转发给内部认证服务进行校验。
- **PHP**：负责验证码、Token 和身份验证逻辑。
- **Redis**：保存动态验证码、认证 Token 和失败次数。
- **微信**：负责向用户发送一次性动态验证码。

最终实现的效果是：多个网站共用一套认证逻辑，不需要修改各自项目的业务代码。

## 一、选择合适的认证方案

实现多个网站统一认证有多种方式。

| 方案 | 优点 | 缺点 |
|---|---|---|
| Nginx + Authelia | 支持 SSO、双因素认证、统一用户管理 | 需要额外部署认证服务 |
| Nginx Basic Auth | 配置简单、资源占用低 | 登录体验简单，用户管理能力有限 |
| Cloudflare Zero Trust | 边缘节点认证，服务器无额外负担 | 依赖 Cloudflare |
| PHP auto_prepend_file | 可以复用现有 PHP 认证逻辑 | 只能拦截 PHP 请求 |
| Nginx auth_request + PHP | 认证逻辑统一，支持静态和动态资源 | 需要提供内部认证接口 |

如果现有项目已经使用 PHP 和 Redis，并且已经实现了微信动态验证码登录，那么使用 Nginx `auth_request` 是一种比较合适的方案。

### 为什么选择 auth_request？

PHP 的 `auto_prepend_file` 可以在执行 PHP 脚本之前自动引入指定文件。

但是，它只能处理 PHP 请求，无法直接保护以下资源：

- HTML 页面
- JavaScript 文件
- CSS 文件
- 图片
- Excel、PDF 等下载文件

而 Nginx `auth_request` 工作在 Web 请求入口层，可以在请求进入业务项目之前进行统一认证。

因此，它更适合保护整个网站，而不仅仅是 PHP 页面。

## 二、整体认证架构

整个认证流程如下：

```text
                  浏览器
                     |
                     | HTTPS 请求
                     v
                 Nginx 网关
                     |
                     | auth_request
                     v
               内部 PHP 认证接口
                     |
                     v
                   Redis
                     |
                  验证身份
                     |
          +----------+----------+
          |                     |
          v                     v
       HTTP 200              HTTP 401
          |                     |
          v                     v
      放行原请求             弹出认证窗口
          |
          v
        目标网站
```

具体流程：

1. 用户访问需要保护的网站。
2. Nginx 拦截请求，并向内部认证接口发送子请求。
3. PHP 获取浏览器提交的认证信息。
4. PHP 查询 Redis，验证动态验证码或者已有 Token。
5. 验证成功后返回 HTTP 200。
6. Nginx 放行原始请求，将其转发给对应的业务项目。
7. 验证失败则返回 HTTP 401，要求浏览器重新提供认证信息。

首次认证成功后，PHP 会设置一个共享域名 Cookie。

由于这几个网站都属于 `example.com` 的二级域名，因此可以通过父域 Cookie 实现多个网站之间的登录状态共享。

## 三、创建公共 PHP 认证服务

不需要在每个项目中单独引入认证文件，可以将认证代码放在服务器的公共目录中。

例如：

```text
/data/common/
├── auth.php
└── auth.conf.php
```

其中：

- `auth.php`：统一认证逻辑。
- `auth.conf.php`：Redis 连接配置。

Nginx 通过内部认证接口调用这个 PHP 文件。

### 1. 域名白名单校验

首先限制允许使用认证服务的网站。

```php
$allowed_hosts = [
    'crm.example.com',
    'backend.example.com',
    'mantis.example.com',
    'tlink.example.com',
];

$host = strtolower($_SERVER['HTTP_HOST'] ?? '');

if (!in_array($host, $allowed_hosts, true)) {
    http_response_code(403);
    exit;
}
```

注意：

`HTTP_HOST` 获取的是域名，而不是完整 URL，因此白名单中不能写 `https://`。

如果使用非标准端口，还需要单独处理端口与域名的校验。

### 2. 加载 Redis 配置

将 Redis 的连接信息放在独立配置文件中：

```php
$config = require __DIR__ . '/auth.conf.php';
```

使用带连接超时的方式连接 Redis：

```php
try {
    $redis = new Redis();

    $redis->connect(
        $config['redis']['host'],
        $config['redis']['port'],
        1.5
    );

    if (!empty($config['redis']['auth'])) {
        $redis->auth($config['redis']['auth']);
    }
} catch (Throwable $e) {
    error_log('Authentication Redis error: ' . $e->getMessage());

    http_response_code(503);
    exit;
}
```

如果 Redis 不可用，应返回 HTTP 503，而不是在认证服务异常时直接放行。

### 3. 支持 Basic 和 Token 两种认证方式

整个认证逻辑主要分为两种情况。

**Basic 认证**

浏览器提交用户名和一次性动态验证码。

PHP 从 Redis 中读取对应用户的验证码，并检查：

- 验证码是否存在。
- 验证码是否过期。
- 用户输入是否正确。
- 验证码是否已经被使用。

验证成功后，生成一个新的 Token。

**Token 认证**

首次认证成功后，PHP 将随机生成的 Token 保存到 Redis，并通过 Cookie 返回给浏览器。

后续访问其他网站时，浏览器自动携带 Cookie，PHP 只需要验证 Token 即可，不需要重复输入验证码。

Token 应使用密码学安全的随机数生成：

```php
$authtoken = bin2hex(random_bytes(32));

$redis->hSet(
    'authtoken',
    $username,
    $authlog . ',' . $authtoken
);
```

不要再使用时间戳、IP 和验证码组合生成 MD5 Token，因为这些数据具有可预测性。

比较 Token 时应使用：

```php
hash_equals($storedToken, $submittedToken);
```

避免 PHP 弱类型比较带来的问题，并降低时序信息泄露风险。

### 4. 设置安全 Cookie

认证成功后，需要向浏览器写入认证 Cookie：

```php
setcookie('HTTP_AUTHORIZATION', $value, [
    'expires'  => $expires,
    'path'     => '/',
    'domain'   => 'example.com',
    'secure'   => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

几个重要参数：

- `Secure`：只允许通过 HTTPS 传输。
- `HttpOnly`：禁止 JavaScript 读取 Cookie。
- `SameSite=Lax`：提供额外的 CSRF 防护。
- `Domain`：使用父域名，实现多个二级域名共享 Cookie。

只有在所有受保护的网站都属于同一个可信父域名时，才适合使用这种共享 Cookie 方式。

## 四、增加 IP 绑定校验

为了避免认证 Cookie 被盗用后在其他网络环境中直接使用，可以在生成 Token 时记录用户的登录 IP。

```php
$ip = $_SERVER['HTTP_X_REAL_IP']
    ?? $_SERVER['REMOTE_ADDR'];

$authlog = implode(',', [
    time(),
    '***',
    $ip,
    $authtoken
]);
```

后续验证 Token 时，同时检查当前请求 IP 和登录时的 IP 是否一致。

```php
if (!hash_equals($loginIp, $currentIp)) {
    error_log(sprintf(
        '[Auth Security] IP mismatch: user=%s login_ip=%s current_ip=%s',
        $username,
        $loginIp,
        $currentIp
    ));

    $redis->hDel('authtoken', $username);

    auth_fail();
}
```

如果 IP 不一致：

1. 记录安全审计日志。
2. 删除 Redis 中对应用户的 Token。
3. 当前请求返回认证失败。
4. 用户需要重新通过微信验证码登录。

### IP 绑定需要注意的问题

严格 IP 匹配可以提高 Cookie 防盗用能力，但也可能影响正常办公。

例如：

- 从公司 Wi-Fi 切换到手机热点。
- 使用不同的网络出口。
- IPv6 地址发生变化。
- 使用不同的 VPN 节点。

可以考虑 IPv4 `/24` 网段匹配作为兼容方案，但这会降低 IP 绑定的安全强度，而且无法直接解决 IPv6 地址变化的问题。

如果是对安全性要求较高的内部管理系统，建议先使用严格 IP 匹配，并根据实际办公网络情况决定是否放宽。

另外，不能直接信任客户端提交的 `X-Real-IP`。必须由 Nginx 覆盖这个请求头，确保 PHP 获取的是经过可信代理处理的客户端地址。

如果服务器前面还有 CDN 或负载均衡器，需要先正确配置 Nginx Real IP 模块和可信代理地址。

## 五、加固微信端动态验证码生成逻辑

原来的验证码生成逻辑：

```php
$pwd = mt_rand(100000, 999999);

Redis::hset(
    'authcode',
    $result->phone,
    "$time,$pwd"
);
```

存在几个问题：

1. `mt_rand()` 不适合生成安全敏感的验证码。
2. 没有生成频率限制。
3. 连续请求可能覆盖之前的验证码。
4. 手机号格式可能与认证端不一致。

建议修改为：

```php
$phone = trim((string)($result->phone ?? ''));

if (!preg_match('/^1[3-9]\d{9}$/', $phone)) {
    return;
}

$time = time();

// 30 秒内不重复生成验证码。
$existing = Redis::hget('authcode', $phone);

if ($existing !== false) {
    $parts = explode(',', $existing);

    if (
        isset($parts[0]) &&
        ($time - (int)$parts[0]) < 30
    ) {
        return;
    }
}

// 使用密码学安全随机数。
$pwd = (string) random_int(100000, 999999);

// 保存验证码和生成时间。
Redis::hset('authcode', $phone, "$time,$pwd");

// 后续通过微信发送验证码。
```

主要改进：

- 使用 `random_int()` 替代 `mt_rand()`。
- 检查手机号格式。
- 增加验证码生成频率限制。
- 保持 Redis 中的数据格式与认证端一致。

这里的限流只是基础示例，正式环境还应该增加基于用户和来源 IP 的限流，并考虑使用 Redis 原子操作防止并发覆盖。

另外，微信端生成验证码使用的手机号，必须与浏览器认证时解析出的用户名保持一致。

## 六、创建 Nginx 公共认证配置

目前 Nginx 的站点配置统一放在：

```text
/etc/nginx/conf.d/
```

为了让多个网站复用认证配置，可以将认证逻辑抽离为一个公共配置片段。

有两种存放方式：

```text
/etc/nginx/snippets/wechat_auth.conf
```

或者：

```text
/etc/nginx/conf.d/snippets/wechat_auth.conf
```

第二种也可以正常使用，前提是 Nginx 主配置使用的是：

```nginx
include /etc/nginx/conf.d/*.conf;
```

这个通配符只匹配 `conf.d` 目录下的第一层文件，不会递归加载子目录中的文件。

### 1. 创建公共配置文件

创建：

```text
/etc/nginx/conf.d/snippets/wechat_auth.conf
```

配置内容：

```nginx
# 开启统一前置认证。
auth_request /internal-wechat-auth;

# 获取 PHP 认证接口返回的 Cookie。
auth_request_set $auth_cookie $upstream_http_set_cookie;
add_header Set-Cookie $auth_cookie always;

# 认证失败时返回浏览器 Basic Auth 挑战。
error_page 401 = @wechat_auth_401;

location @wechat_auth_401 {
    add_header Set-Cookie $auth_cookie always;
    add_header WWW-Authenticate 'Basic realm="example.com"' always;

    return 401;
}

# 内部认证接口。
location = /internal-wechat-auth {
    internal;

    fastcgi_pass 127.0.0.1:9002;

    include fastcgi_params;

    fastcgi_param SCRIPT_FILENAME /data/common/auth.php;
    fastcgi_param HTTP_HOST $host;
    fastcgi_param HTTP_COOKIE $http_cookie;
    fastcgi_param HTTP_AUTHORIZATION $http_authorization;

    # 使用 Nginx 确定的客户端 IP。
    fastcgi_param HTTP_X_REAL_IP $remote_addr;

    # 不向认证脚本传递原始请求 Body。
    fastcgi_pass_request_body off;
    fastcgi_param CONTENT_LENGTH "";
}
```

其中：

- `auth_request`：启用前置认证。
- `auth_request_set`：获取内部认证接口返回的 Cookie。
- `error_page`：处理认证失败的 HTTP 401。
- `internal`：禁止外部直接访问内部认证接口。
- `fastcgi_pass`：将认证请求交给 PHP-FPM。
- `SCRIPT_FILENAME`：指定公共 PHP 认证文件。

PHP 认证接口应该明确返回：

- 验证成功：HTTP 200。
- 验证失败：HTTP 401。
- Redis 等认证后端不可用：HTTP 503。

由于 Nginx 的认证子请求不会自动将上游的 `Set-Cookie` 和 `WWW-Authenticate` 全部透传给浏览器，因此需要通过 `auth_request_set` 和响应头配置显式处理。

这里不建议在 Nginx 的每个 401 响应中无条件删除 Cookie。Cookie 的失效处理应该由 PHP 认证服务控制，避免并发请求时相互覆盖。

## 七、将认证配置接入现有网站

以现有的 `backend.example.com` 为例。

当前 PHP-FPM 监听地址为：

```text
127.0.0.1:9002
```

网站根目录：

```text
/var/www/backend.example.com/public
```

在原有 HTTPS server 块中加入公共认证配置即可：

```nginx
server {
    listen 443 ssl;
    http2 on;

    server_name backend.example.com;

    root /var/www/backend.example.com/public;
    index index.html index.htm index.php;

    ssl_certificate /etc/nginx/cert/x.example.com.pem;
    ssl_certificate_key /etc/nginx/cert/x.example.com.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    # 引入公共认证配置。
    include /etc/nginx/conf.d/snippets/wechat_auth.conf;

    location = / {
        return 301 https://backend.example.com/index;
    }

    location / {
        client_max_body_size 10m;

        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        client_max_body_size 30m;

        fastcgi_connect_timeout 300;
        fastcgi_read_timeout 300;
        fastcgi_send_timeout 300;

        fastcgi_pass 127.0.0.1:9002;
        fastcgi_index index.php;

        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        include fastcgi_params;
    }
}
```

原有 PHP-FPM 配置不需要改变。

另外三个网站也只需要在各自的 HTTPS server 块中加入：

```nginx
include /etc/nginx/conf.d/snippets/wechat_auth.conf;
```

这样就完成了认证逻辑的统一接入。

原有的 `upstream laravels` 配置可以继续保留。因为认证发生在 Nginx 请求入口，所以无论后端使用 PHP-FPM 还是 LaravelS，都可以使用同一套前置认证机制。

## 八、完整部署步骤

### 第一步：创建目录

```bash
mkdir -p /etc/nginx/conf.d/snippets
mkdir -p /data/common
```

### 第二步：放置认证文件

确保以下文件存在：

```text
/data/common/auth.php
/data/common/auth.conf.php
/etc/nginx/conf.d/snippets/wechat_auth.conf
```

同时确保 PHP-FPM 运行用户可以读取 PHP 文件和配置文件，并限制 Redis 密码等敏感信息的文件权限。

### 第三步：修改四个网站配置

分别编辑 `crm`、`backend`、`mantis` 和 `tlink` 的 Nginx 配置文件。

在每个网站的 HTTPS server 块中添加：

```nginx
include /etc/nginx/conf.d/snippets/wechat_auth.conf;
```

不要将这个配置直接放在 Nginx 主配置文件的顶层。

### 第四步：检查模块

检查 Nginx 是否支持 `auth_request`：

```bash
nginx -V 2>&1 | grep -o with-http_auth_request_module
```

如果能够输出：

```text
with-http_auth_request_module
```

说明当前 Nginx 包含该模块。

### 第五步：测试并重载

先检查配置：

```bash
nginx -t
```

如果没有错误，再执行：

```bash
nginx -s reload
```

### 第六步：测试认证流程

建议按照以下顺序测试：

1. 清除浏览器 Cookie，访问任意一个受保护网站。
2. 确认浏览器弹出 Basic Auth 认证窗口。
3. 输入手机号和微信收到的动态验证码。
4. 确认 PHP 成功验证验证码。
5. 确认浏览器收到认证 Cookie。
6. 访问另一个受保护的二级域名。
7. 确认可以直接通过已有 Cookie 认证，无需再次输入验证码。

还需要测试验证码过期、验证码错误、Token 过期、IP 变化和 Redis 连接失败等情况。

## 九、上线前需要注意的安全问题

### 1. 并发请求与一次性验证码

浏览器打开网页时，通常会同时请求 HTML、JS、CSS 和图片等资源。

如果这些请求都携带相同的 Basic 认证信息，就可能同时触发多个认证子请求。

简单的：

```php
$redis->hGet('authcode', $username);
$redis->hDel('authcode', $username);
```

不是原子操作。

因此，建议使用 Redis Lua 脚本或其他原子比较并删除操作，确保同一个验证码只能成功消费一次。

同时要避免一个并发请求失败后，错误地清除另一个请求刚刚写入的有效 Cookie。

### 2. 登录失败限流

建议通过 Redis 对用户名和来源 IP 分别记录失败次数。

例如：

- 1 分钟内限制失败次数。
- 超过阈值后临时锁定。
- 对验证码生成接口增加频率限制。

避免攻击者通过反复提交错误验证码消耗正常用户的验证码。

### 3. Token 过期管理

Token 应当同时设置 Redis 过期时间和浏览器 Cookie 过期时间。

服务端必须独立验证 Token 是否过期，不能只依赖浏览器是否还保存着 Cookie。

### 4. 多设备登录

当前示例使用用户名作为 Redis Hash 的 Field：

```text
authtoken
    └── username
```

意味着同一个用户的新登录可能覆盖之前的 Token。

如果需要支持同一个用户在多个设备上同时登录，应当使用独立的 Session ID 设计，而不是每个用户只保存一个 Token。

### 5. 特殊接口白名单

某些业务接口可能不需要登录，例如：

- 微信支付回调。
- Webhook。
- 第三方 API 回调。
- 健康检查接口。

这些接口需要单独规划认证策略。

如果需要跳过认证，应当使用精确的路径匹配，并确保不会意外暴露其他敏感资源。

### 6. 静态资源保护

`auth_request` 默认会检查受保护网站的静态资源请求。

这对于后台导出文件、报表、图片和其他敏感文件非常重要。

不要为了减少认证请求次数，就直接放开所有 JS、CSS、图片或下载目录，除非已经确认其中不包含敏感内容。

## 总结

通过 Nginx `auth_request`、PHP 和 Redis，可以为多个网站建立统一的前置认证服务。

与在每个项目中单独引入认证代码相比，这种方式具有更好的可维护性，也可以在不修改现有业务项目的情况下统一保护静态和动态资源。

整个方案的核心是：

- 在 Nginx 网关层统一拦截请求。
- 将 PHP 认证逻辑放在公共目录中。
- 使用 Redis 管理动态验证码和认证 Token。
- 使用安全随机数生成 Token。
- 通过 Secure、HttpOnly 和 SameSite 保护 Cookie。
- 通过可信代理配置获取真实客户端 IP。
- 正确处理并发、限流和 Token 过期问题。

对于多个系统共用一个主域名的内部管理平台，这是一种实用的统一认证架构。