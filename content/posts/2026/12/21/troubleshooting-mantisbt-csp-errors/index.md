+++
title = "Troubleshooting MantisBT CSP Errors: Nginx, PHP, and Base64 Images"
slug = "troubleshooting-mantisbt-csp-errors"
date = 2026-12-21T14:00:00+08:00
lastmod = 2026-12-21T14:00:00+08:00
description = "A practical guide to troubleshooting MantisBT Content Security Policy errors by inspecting Nginx configurations, centralized authentication, PHP response headers, and Base64 image restrictions."
tags = ["MantisBT", "Nginx", "PHP", "CSP", "Web Security", "Troubleshooting"]
categories = ["Development"]
draft = false

toc = true

image = "cover.png"
image_alt = "Troubleshooting MantisBT CSP errors with Nginx, PHP, and Base64 image security policies."

+++


# Troubleshooting MantisBT CSP Errors: Nginx, PHP, and Base64 Images

When using MantisBT, you may encounter a browser console error similar to the following:

```text
Loading the image 'data:image/png;base64,...' violates the following
Content Security Policy directive: "img-src 'self'".
The action has been blocked.
```

This error indicates that the browser's Content Security Policy (CSP) prevents the page from loading an image embedded directly in HTML using a Base64 data URI.

This commonly happens when users paste screenshots directly into issue descriptions or notes through a rich-text editor or an image-pasting plugin.

In this article, we will investigate the problem by examining the Nginx configuration, the centralized authentication mechanism, and the PHP application response headers.

## 1. Understanding the CSP Error

Content Security Policy is a browser security mechanism that controls which resources a web page is allowed to load.

For example:

```http
Content-Security-Policy: default-src 'self'; img-src 'self';
```

The `img-src 'self'` directive only allows images from the same origin.

It does not allow Base64-encoded images such as:

```html
<img src="data:image/png;base64,iVBORw0KGgo..." />
```

To allow both same-origin images and Base64 images, the policy needs to include the `data:` scheme:

```http
Content-Security-Policy: default-src 'self'; img-src 'self' data:;
```

There are two possible approaches:

- Use regular image attachments instead of pasting screenshots directly into issue descriptions.
- Modify the CSP policy to explicitly allow Base64 images.

If you administer the MantisBT server, identifying which component generates the CSP header is the first step.

## 2. Inspecting the Nginx Server Configuration

The first step was to inspect the Nginx virtual host configuration for `mantis.demo.com`.

The relevant configuration included:

```nginx
server {
    listen 443 ssl;
    http2 on;

    server_name mantis.demo.com;
    root /var/www/mantis.demo.com;
    index index.php;

    client_max_body_size 30m;

    # Centralized authentication
    include /etc/nginx/conf.d/snippets/wechat_auth.conf;

    # Block access to sensitive directories
    location ~ /\.(git|env|svn|htaccess) {
        deny all;
    }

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

    # Prevent PHP execution in uploaded files
    location ^~ /uploads/ {
        location ~ \.php$ {
            deny all;
        }
    }

    # Static resources and regular files
    location / {
        try_files $uri $uri/ =404;
    }

    # Allow PHP execution only for approved entry points
    location ~ ^/([^/]+\.php|css/(common_config|status_config)\.php|api/rest/index\.php)$ {
        fastcgi_connect_timeout 300;
        fastcgi_read_timeout 300;
        fastcgi_send_timeout 300;

        fastcgi_pass php7234-internal-demo:9000;
        fastcgi_index index.php;

        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        include fastcgi_params;
    }

    # Block all other PHP scripts
    location ~ \.php$ {
        deny all;
    }
}
```

After reviewing this configuration, there was no explicit `add_header Content-Security-Policy` directive.

Therefore, this server block did not appear to be directly responsible for generating the restrictive CSP policy.

However, it included another configuration file:

```nginx
include /etc/nginx/conf.d/snippets/wechat_auth.conf;
```

This became the next investigation target.

## 3. Inspecting the Centralized Authentication Configuration

The website uses a centralized WeChat authentication mechanism to protect access to MantisBT.

The relevant configuration is:

```nginx
# Enable authentication
auth_request /internal-wechat-auth;

# Handle unauthorized requests
error_page 401 = @login_redirect;

location @login_redirect {
    return 302 https://$http_host/__wechat_auth__?action=login_page&rd=$scheme://$http_host$request_uri;
}

# Authentication page and submission endpoint
location = /__wechat_auth__ {
    auth_request off;

    include fastcgi_params;

    fastcgi_pass php7234-web-demo:9000;
    fastcgi_param SCRIPT_FILENAME /var/www/verify/wechatauth/index.php;
    fastcgi_param QUERY_STRING $query_string;
    fastcgi_param REQUEST_URI $request_uri;
    fastcgi_param REQUEST_METHOD $request_method;
    fastcgi_param CONTENT_TYPE $content_type;
    fastcgi_param CONTENT_LENGTH $content_length;
    fastcgi_param HTTP_X_REAL_IP $remote_addr;
}

# Internal authentication endpoint
location = /internal-wechat-auth {
    internal;

    include fastcgi_params;

    fastcgi_pass php7234-web-demo:9000;
    fastcgi_param SCRIPT_FILENAME /var/www/verify/wechatauth/index.php;
    fastcgi_param HTTP_HOST $http_host;
    fastcgi_param HTTP_COOKIE $http_cookie;
    fastcgi_param HTTP_X_REAL_IP $remote_addr;

    fastcgi_pass_request_body off;
    fastcgi_param CONTENT_LENGTH "";
}

# Allow favicon access
location = /favicon.ico {
    auth_request off;
    log_not_found off;
    access_log off;
}
```

After inspecting this file, we found that it did not contain any explicit CSP configuration either.

There were no directives such as:

```nginx
add_header Content-Security-Policy "...";
```

This made it less likely that Nginx itself was directly defining the restrictive image policy.

However, the authentication page is served by a PHP application:

```text
/var/www/verify/wechatauth/index.php
```

That application could still generate its own HTTP response headers.

## 4. Checking Which Component Generates the CSP Header

At this point, there were two main possibilities:

1. The centralized authentication application generates the restrictive CSP header.
2. MantisBT generates the CSP header through its own PHP code.

The important distinction is whether the error occurs on the authentication page or after successfully entering MantisBT.

### 4.1 Check the Authentication Application

The authentication page is implemented in:

```text
/var/www/verify/wechatauth/index.php
```

Search the application source code for CSP-related configuration:

```bash
grep -rnE "Content-Security-Policy|img-src" \
    /var/www/verify/wechatauth/
```

If the application contains something similar to:

```php
header(
    "Content-Security-Policy: default-src 'self'; img-src 'self'"
);
```

Then Base64 images will be blocked on pages using that policy.

The image directive would need to include `data:`:

```php
header(
    "Content-Security-Policy: default-src 'self'; img-src 'self' data:"
);
```

The actual policy should preserve the application's other security restrictions.

### 4.2 Check the MantisBT Application

If the error occurs after authentication, investigate the MantisBT application itself.

Search its source code for CSP-related headers:

```bash
grep -rnE "Content-Security-Policy|img-src" \
    /var/www/mantis.demo.com/
```

Pay particular attention to:

```text
core/http_api.php
```

This is a relevant location to investigate because MantisBT's HTTP response handling may generate security-related headers.

Also inspect:

```text
config/config_inc.php
```

MantisBT supports custom HTTP response headers through its configuration.

## 5. Configuring MantisBT to Allow Base64 Images

If the CSP header is generated by MantisBT and the application needs to support Base64 images, you can configure a custom response header in:

```text
config/config_inc.php
```

For example:

```php
$g_custom_headers = array(
    "Content-Security-Policy: default-src 'self'; img-src 'self' data:; frame-ancestors 'none'; style-src 'self' 'unsafe-inline'; script-src 'self'"
);
```

The important change is:

```text
img-src 'self' data:
```

This allows the browser to load:

- Images hosted on the same origin.
- Base64-encoded images using the `data:` scheme.

**Important:** Do not blindly replace an existing CSP policy with this example. The policy must be adapted to your application's actual requirements, including any external resources, plugins, scripts, and stylesheets.

Also, verify that your MantisBT version supports the `$g_custom_headers` configuration and that the custom header is not overridden or duplicated elsewhere.

No Nginx restart is necessary when changing a PHP application configuration file, although PHP-FPM or application-level caching may need attention depending on the environment.

## 6. Verifying the Actual HTTP Response Headers

Instead of guessing which configuration file is responsible, inspect the actual HTTP response.

Use:

```bash
curl -Ik https://mantis.demo.com
```

Look for a response header similar to:

```http
Content-Security-Policy: default-src 'self'; img-src 'self'
```

For a more precise investigation, check the authentication endpoint and an authenticated MantisBT page separately.

For example:

```bash
curl -Ik https://mantis.demo.com/__wechat_auth__?action=login_page
```

For authenticated pages, use a valid session cookie when necessary:

```bash
curl -Ik \
    -H "Cookie: YOUR_SESSION_COOKIE" \
    https://mantis.demo.com/
```

You can also inspect the response directly in your browser:

1. Open Developer Tools with `F12`.
2. Select the Network tab.
3. Reload the page.
4. Select the affected document request.
5. Open Response Headers.
6. Find `Content-Security-Policy`.

This helps identify the policy actually delivered to the browser.

If multiple CSP headers are present, remember that browsers enforce all applicable policies. Adding a second, more permissive policy does not necessarily override an existing restrictive one.

## 7. Additional Nginx Security Considerations

During the investigation, several other Nginx rules deserved attention.

Although these rules were not directly responsible for the Base64 image error, they could affect normal MantisBT functionality.

### 7.1 PHP Execution Restrictions

The configuration only allows PHP execution for approved entry points:

```nginx
location ~ ^/([^/]+\.php|css/(common_config|status_config)\.php|api/rest/index\.php)$ {
    fastcgi_pass php7234-internal-demo:9000;
}
```

All other PHP requests are denied:

```nginx
location ~ \.php$ {
    deny all;
}
```

This is a useful security measure for preventing arbitrary PHP execution in directories such as plugins and upload locations.

However, some MantisBT versions or third-party plugins may require additional PHP entry points.

If a feature returns `403 Forbidden`, check whether its PHP endpoint is included in the allowlist before changing the security restrictions.

### 7.2 Static File Handling

The following rule:

```nginx
location / {
    try_files $uri $uri/ =404;
}
```

only serves existing files and directories.

It does not automatically route arbitrary requests to `index.php`.

This is suitable for applications that use direct PHP entry points, but REST API routes and other application-specific URLs may require explicit routing rules.

For example:

```nginx
location /api/rest/ {
    try_files $uri /api/rest/index.php?$query_string;
}
```

Only enable additional routing when it is required by your installed MantisBT version and API configuration.

### 7.3 Upload Directory Protection

The configuration also blocks PHP execution inside the upload directory:

```nginx
location ^~ /uploads/ {
    location ~ \.php$ {
        deny all;
    }
}
```

This is an important security measure.

User-uploaded files should never be allowed to execute as PHP scripts.

## 8. Troubleshooting Checklist

When MantisBT reports that Base64 images are blocked by CSP, follow this sequence:

1. **Identify the affected page.** Determine whether the error occurs on the authentication page or inside MantisBT.
2. **Inspect the Nginx virtual host.** Search for `add_header Content-Security-Policy`.
3. **Inspect included configuration files.** Pay particular attention to centralized authentication snippets.
4. **Inspect the authentication PHP application.** Search for CSP headers in `wechatauth/index.php` and its dependencies.
5. **Inspect MantisBT source code.** Check its HTTP response handling and custom header configuration.
6. **Check actual response headers.** Use `curl -I` or browser Developer Tools.
7. **Modify the correct component.** Add `data:` to the existing `img-src` directive only when Base64 images are required.
8. **Verify the result.** Reload the page and confirm that the browser no longer reports the CSP violation.

## Conclusion

A Content Security Policy error involving Base64 images does not necessarily mean that Nginx is responsible.

In a deployment where Nginx handles centralized authentication and forwards requests to different PHP-FPM containers, the response header may originate from several layers:

- Nginx configuration.
- The centralized authentication application.
- MantisBT itself.
- Third-party plugins or application middleware.

The most reliable troubleshooting approach is to inspect the actual HTTP response headers and trace them back to the component that generates them.

If Base64 images are required, adding `data:` to the existing `img-src` directive can resolve the issue without unnecessarily weakening other security restrictions.

The key is to identify the source of the CSP header before making configuration changes.