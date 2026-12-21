+++
title = "排查 MantisBT CSP 错误：Nginx、PHP 与 Base64 图片加载问题"
slug = "troubleshooting-mantisbt-csp-errors"
date = 2026-12-21T14:00:00+08:00
lastmod = 2026-12-21T14:00:00+08:00
description = "通过检查 Nginx 配置、统一身份认证、PHP 响应头和 CSP 安全策略，排查 MantisBT 无法加载 Base64 内嵌图片的问题。"
tags = ["MantisBT", "Nginx", "PHP", "CSP", "Web Security", "Troubleshooting"]
categories = ["Web Development", "Server Administration"]
draft = false

toc = true

image = "cover.png"
image_alt = "Troubleshooting MantisBT CSP errors with Nginx, PHP, and Base64 image security policies."


+++

# 排查 MantisBT CSP 错误：Nginx、PHP 与 Base64 图片加载问题

在使用 MantisBT（缺陷跟踪管理系统）时，有时会遇到浏览器控制台出现以下错误：

```text
Loading the image 'data:image/png;base64,...' violates the following
Content Security Policy directive: "img-src 'self'".
The action has been blocked.
```

这个错误表示浏览器的内容安全策略（Content Security Policy，简称 CSP）阻止了页面加载通过 Base64 Data URI 直接嵌入 HTML 的图片。

这种情况通常发生在用户通过富文本编辑器或图片粘贴插件，直接将截图粘贴到问题描述或备注内容中时。

本文将结合实际排查过程，从 Nginx 配置、统一身份认证机制以及 PHP 应用响应头三个方面，逐步定位问题原因。

## 1. 理解 CSP 错误

内容安全策略（CSP）是一种浏览器安全机制，用于控制网页允许加载哪些来源的资源。

例如：

```http
Content-Security-Policy: default-src 'self'; img-src 'self';
```

其中：

```text
img-src 'self'
```

表示只允许加载当前网站同源地址下的图片。

但它不允许直接加载 Base64 编码的图片，例如：

```html
<img src="data:image/png;base64,iVBORw0KGgo..." />
```

如果希望同时允许同源图片和 Base64 图片，需要在 CSP 策略中加入 `data:`：

```http
Content-Security-Policy: default-src 'self'; img-src 'self' data:;
```

解决这个问题通常有两种思路：

- 使用普通图片附件上传，避免直接将截图粘贴到问题描述中。
- 修改 CSP 策略，明确允许加载 Base64 图片。

如果你是 MantisBT 的服务器管理员，首先需要确定究竟是哪个组件生成了 CSP 响应头。

## 2. 检查 Nginx 网站配置

首先检查 `mantis.qeeniao.com` 对应的 Nginx 虚拟主机配置。

其中比较重要的配置如下：

```nginx
server {
    listen 443 ssl;
    http2 on;

    server_name mantis.qeeniao.com;
    root /var/www/mantis.qeeniao.com;
    index index.php;

    client_max_body_size 30m;

    # 统一身份认证
    include /etc/nginx/conf.d/snippets/wechat_auth.conf;

    # 禁止访问隐藏文件
    location ~ /\.(git|env|svn|htaccess) {
        deny all;
    }

    # 禁止访问敏感目录
    location ^~ /config/ {
        deny all;
    }

    location ^~ /core/ {
        deny all;
    }

    location ^~ /library/ {
        deny all;
    }

    location ^~ /doc/ {
        deny all;
    }

    location ^~ /scripts/ {
        deny all;
    }

    # 禁止上传目录执行 PHP
    location ^~ /uploads/ {
        location ~ \.php$ {
            deny all;
        }
    }

    # 静态资源及普通文件
    location / {
        try_files $uri $uri/ =404;
    }

    # PHP 执行白名单
    location ~ ^/([^/]+\.php|css/(common_config|status_config)\.php|api/rest/index\.php)$ {
        fastcgi_connect_timeout 300;
        fastcgi_read_timeout 300;
        fastcgi_send_timeout 300;

        fastcgi_pass php7234-internal-qeeniao:9000;
        fastcgi_index index.php;

        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        include fastcgi_params;
    }

    # 拦截其他 PHP 请求
    location ~ \.php$ {
        deny all;
    }
}
```

检查这份配置后，可以发现其中并没有明确设置：

```nginx
add_header Content-Security-Policy "...";
```

因此，当前虚拟主机配置看起来并没有直接生成限制 Base64 图片的 CSP 策略。

不过，配置中引入了另外一个文件：

```nginx
include /etc/nginx/conf.d/snippets/wechat_auth.conf;
```

这就成为了下一步排查的重点。

## 3. 检查统一身份认证配置

当前网站使用了统一的微信认证机制，通过 Nginx 的 `auth_request` 模块保护 MantisBT 的访问。

相关配置如下：

```nginx
# 开启统一身份认证
auth_request /internal-wechat-auth;

# 处理未授权请求
error_page 401 = @login_redirect;

location @login_redirect {
    return 302 https://$http_host/__wechat_auth__?action=login_page&rd=$scheme://$http_host$request_uri;
}

# 登录页面及登录提交接口
location = /__wechat_auth__ {
    auth_request off;

    include fastcgi_params;

    fastcgi_pass php7234-web-qeeniao:9000;
    fastcgi_param SCRIPT_FILENAME /var/www/verify/wechatauth/index.php;
    fastcgi_param QUERY_STRING $query_string;
    fastcgi_param REQUEST_URI $request_uri;
    fastcgi_param REQUEST_METHOD $request_method;
    fastcgi_param CONTENT_TYPE $content_type;
    fastcgi_param CONTENT_LENGTH $content_length;
    fastcgi_param HTTP_X_REAL_IP $remote_addr;
}

# 内部认证接口
location = /internal-wechat-auth {
    internal;

    include fastcgi_params;

    fastcgi_pass php7234-web-qeeniao:9000;
    fastcgi_param SCRIPT_FILENAME /var/www/verify/wechatauth/index.php;
    fastcgi_param HTTP_HOST $http_host;
    fastcgi_param HTTP_COOKIE $http_cookie;
    fastcgi_param HTTP_X_REAL_IP $remote_addr;

    fastcgi_pass_request_body off;
    fastcgi_param CONTENT_LENGTH "";
}

# 仅允许访问网站图标
location = /favicon.ico {
    auth_request off;
    log_not_found off;
    access_log off;
}
```

检查这份配置后，同样没有发现明确设置 CSP 的指令。

例如，没有以下配置：

```nginx
add_header Content-Security-Policy "...";
```

因此，Nginx 配置本身直接生成 CSP 限制的可能性进一步降低。

不过，统一认证页面实际上由另一个 PHP 应用负责处理：

```text
/var/www/verify/wechatauth/index.php
```

这个 PHP 应用仍然有可能通过 `header()` 函数主动设置 HTTP 响应头。

## 4. 确认 CSP 响应头的实际来源

经过前面的排查，目前主要有两个可能的来源：

1. 统一身份认证 PHP 应用生成了 CSP 响应头。
2. MantisBT 自身生成了 CSP 响应头。

需要根据报错出现的位置进一步判断。

### 4.1 检查统一认证应用

统一认证页面对应的 PHP 文件是：

```text
/var/www/verify/wechatauth/index.php
```

可以在认证应用目录中搜索 CSP 相关配置：

```bash
grep -rnE "Content-Security-Policy|img-src" \
    /var/www/verify/wechatauth/
```

如果发现类似下面的代码：

```php
header(
    "Content-Security-Policy: default-src 'self'; img-src 'self'"
);
```

那么认证页面就可能因为这条策略而无法加载 Base64 图片。

可以将图片加载策略调整为：

```php
header(
    "Content-Security-Policy: default-src 'self'; img-src 'self' data:"
);
```

实际修改时，需要保留原有策略中的其他安全限制。

### 4.2 检查 MantisBT 应用

如果错误发生在通过统一认证、成功进入 MantisBT 之后，那么就需要进一步检查 MantisBT 自身。

可以在 MantisBT 源码目录中搜索 CSP 相关代码：

```bash
grep -rnE "Content-Security-Policy|img-src" \
    /var/www/mantis.qeeniao.com/
```

重点关注：

```text
core/http_api.php
```

这是值得检查的位置，因为 MantisBT 的 HTTP 响应处理逻辑可能会生成与安全策略相关的响应头。

同时，也需要检查配置文件：

```text
config/config_inc.php
```

MantisBT 支持通过配置自定义 HTTP 响应头。

## 5. 配置 MantisBT 允许加载 Base64 图片

如果最终确认 CSP 响应头由 MantisBT 生成，并且业务确实需要支持 Base64 图片，可以尝试在以下配置文件中进行调整：

```text
config/config_inc.php
```

例如：

```php
$g_custom_headers = array(
    "Content-Security-Policy: default-src 'self'; img-src 'self' data:; frame-ancestors 'none'; style-src 'self' 'unsafe-inline'; script-src 'self'"
);
```

这里最重要的修改是：

```text
img-src 'self' data:
```

它允许浏览器加载：

- 当前网站同源地址下的图片。
- 使用 `data:` 协议的 Base64 内嵌图片。

**注意：** 不要直接使用示例策略覆盖现有 CSP 配置。实际策略需要根据应用需求进行调整，尤其需要考虑第三方插件、外部资源、JavaScript 和 CSS 的加载要求。

另外，需要确认当前 MantisBT 版本支持 `$g_custom_headers` 配置，并检查自定义响应头是否被其他配置覆盖或重复设置。

修改 PHP 应用配置文件通常不需要重启 Nginx。不过，如果环境使用了 PHP OPcache 或应用级缓存，可能还需要根据实际情况处理缓存。

## 6. 验证实际 HTTP 响应头

排查 CSP 问题时，不应该仅凭配置文件推测问题来源，最可靠的方法是直接检查 HTTP 响应头。

可以使用：

```bash
curl -Ik https://mantis.qeeniao.com
```

重点查找类似下面的响应头：

```http
Content-Security-Policy: default-src 'self'; img-src 'self'
```

为了更准确地定位问题，建议分别检查统一认证页面和登录后的 MantisBT 页面。

例如，检查认证页面：

```bash
curl -Ik "https://mantis.qeeniao.com/__wechat_auth__?action=login_page"
```

对于需要登录的 MantisBT 页面，可以携带有效的 Session Cookie：

```bash
curl -Ik \
    -H "Cookie: YOUR_SESSION_COOKIE" \
    https://mantis.qeeniao.com/
```

也可以直接使用浏览器开发者工具检查：

1. 按 `F12` 打开浏览器开发者工具。
2. 选择 Network（网络）选项卡。
3. 刷新当前页面。
4. 选择对应的页面请求。
5. 打开 Response Headers（响应头）。
6. 查找 `Content-Security-Policy`。

通过这种方式，可以直接确认浏览器实际收到的 CSP 策略。

需要注意的是，如果响应中存在多个 CSP 策略，浏览器会同时执行这些策略。新增一个更宽松的 CSP 响应头，并不意味着它可以覆盖之前已经存在的限制。

## 7. Nginx 配置中的其他安全注意事项

在排查 CSP 问题的过程中，还发现当前 Nginx 配置中有一些值得关注的安全规则。

这些规则并不是导致 Base64 图片加载失败的直接原因，但可能影响 MantisBT 的部分正常功能。

### 7.1 PHP 执行白名单

当前配置只允许指定入口文件执行 PHP：

```nginx
location ~ ^/([^/]+\.php|css/(common_config|status_config)\.php|api/rest/index\.php)$ {
    fastcgi_pass php7234-internal-qeeniao:9000;
}
```

其他 PHP 请求则会被拦截：

```nginx
location ~ \.php$ {
    deny all;
}
```

这种方式可以有效减少任意 PHP 文件被执行的风险，尤其适用于限制插件目录和上传目录中的 PHP 文件执行。

但需要注意，某些 MantisBT 版本或第三方插件可能需要访问额外的 PHP 入口。

如果某项功能出现 `403 Forbidden`，应该先检查对应的 PHP 入口是否被加入白名单，而不是直接取消整个 PHP 执行限制。

### 7.2 静态文件处理

当前配置：

```nginx
location / {
    try_files $uri $uri/ =404;
}
```

只允许访问实际存在的文件和目录。

对于不存在的路径，Nginx 会直接返回 404，而不会自动将请求转发给 `index.php`。

这种方式适用于使用独立 PHP 入口文件的应用，但 REST API 或其他应用路由可能需要额外配置。

例如：

```nginx
location /api/rest/ {
    try_files $uri /api/rest/index.php?$query_string;
}
```

只有在当前 MantisBT 版本和 API 配置确实需要时，才应该启用额外的路由规则。

### 7.3 上传目录安全限制

当前配置还禁止上传目录执行 PHP：

```nginx
location ^~ /uploads/ {
    location ~ \.php$ {
        deny all;
    }
}
```

这是一个重要的安全措施。

用户上传的文件不应该被允许作为 PHP 脚本执行，避免攻击者通过上传恶意 PHP 文件获得服务器执行权限。

## 8. MantisBT CSP 错误排查清单

当 MantisBT 出现 Base64 图片被 CSP 拦截的问题时，可以按照以下顺序进行排查：

1. **确认报错页面。** 判断错误发生在统一认证页面，还是登录后的 MantisBT 页面。
2. **检查 Nginx 虚拟主机。** 搜索是否存在 `add_header Content-Security-Policy`。
3. **检查 Nginx 引入文件。** 重点检查统一身份认证配置文件。
4. **检查认证 PHP 应用。** 搜索 `wechatauth/index.php` 及其依赖代码中的 CSP 配置。
5. **检查 MantisBT 源码。** 重点检查 HTTP 响应处理逻辑和自定义响应头配置。
6. **检查实际 HTTP 响应头。** 使用 `curl -I` 或浏览器开发者工具确认 CSP 来源。
7. **修改正确的配置位置。** 如果业务需要 Base64 图片，只在实际生效的 `img-src` 策略中加入 `data:`。
8. **验证修改结果。** 重新加载页面，确认浏览器不再出现 CSP 拦截错误。

## 总结

MantisBT 出现 Base64 图片加载失败的 CSP 错误，并不一定意味着问题出在 Nginx。

在使用 Nginx 统一处理身份认证，并将请求转发到不同 PHP-FPM 容器的部署架构中，CSP 响应头可能来自多个不同的组件：

- Nginx 配置。
- 统一身份认证 PHP 应用。
- MantisBT 自身。
- 第三方插件或应用中间件。

最可靠的排查方式是直接检查 HTTP 响应头，并根据实际请求追踪生成响应头的组件。

如果业务确实需要支持 Base64 图片，可以通过在现有 `img-src` 指令中加入 `data:` 来解决问题，同时保留其他必要的安全限制。

**核心原则：先确认 CSP 响应头的来源，再修改对应配置，不要在没有定位问题的情况下盲目调整 Nginx 或 PHP 配置。**