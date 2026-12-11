+++
title = "Building a Shared Authentication Gateway with Nginx, PHP, and Redis"
slug = "nginx-shared-wechat-auth-gateway"
date = 2026-12-11T10:00:00+08:00
lastmod = 2026-12-11T10:00:00+08:00
description = "Learn how to protect multiple websites with a shared Nginx authentication gateway using auth_request, PHP, Redis, and WeChat verification codes."
categories = ["Development"]
tags = ["Nginx", "PHP", "Redis", "Authentication", "Security", "WeChat"]
draft = false

toc = true

image = "cover.png"
image_alt = "Nginx shared authentication gateway architecture connecting multiple websites with PHP authentication and Redis"
+++

## Introduction

When multiple websites need to be protected by the same authentication mechanism, implementing authentication separately in every application creates unnecessary duplication.

For example, consider an environment with several internal websites:

- `crm.example.com`
- `backend.example.com`
- `mantis.example.com`
- `tlink.example.com`

All four websites need users to authenticate before accessing their pages and resources.

Instead of modifying each application, we can implement authentication at the Nginx reverse proxy layer.

This article explains how to build a shared authentication gateway using:

- **Nginx**: Intercepts incoming requests.
- **Nginx auth_request**: Delegates authentication to an internal endpoint.
- **PHP**: Validates verification codes and authentication tokens.
- **Redis**: Stores temporary verification codes, sessions, and failure counters.
- **WeChat**: Delivers one-time verification codes to users.

The main advantage is that authentication logic is centralized and existing applications do not need to implement their own login mechanisms.

## 1. Choosing an Authentication Architecture

There are several ways to implement authentication across multiple websites.

| Solution | Advantages | Limitations |
|---|---|---|
| Nginx + Authelia | SSO, 2FA, centralized user management | Requires an additional authentication service |
| Nginx Basic Auth | Simple configuration, minimal resource usage | Limited login experience and account management |
| Cloudflare Zero Trust | Authentication at the edge, minimal server overhead | Depends on Cloudflare infrastructure |
| PHP auto_prepend_file | Reuses existing PHP authentication logic | Only protects PHP requests |
| Nginx auth_request + PHP | Centralized authentication, supports static and dynamic resources | Requires an internal authentication endpoint |

For an existing PHP environment that already uses Redis and WeChat verification codes, Nginx `auth_request` is a practical solution.

### Why use auth_request?

PHP's `auto_prepend_file` automatically executes a PHP file before another PHP script.

However, it does not intercept static resources such as:

- HTML files
- JavaScript files
- CSS files
- Images
- Downloadable documents

Nginx `auth_request` works at the reverse proxy layer, allowing authentication checks before requests reach the application.

This makes it suitable for protecting an entire website rather than only PHP scripts.

## 2. Authentication Request Flow

The architecture looks like this:

```text
                  Browser
                     |
                     | HTTPS Request
                     v
                Nginx Gateway
                     |
                     | auth_request
                     v
            Internal PHP Auth Endpoint
                     |
                     v
                   Redis
                     |
              Verify Credentials
                     |
          +----------+----------+
          |                     |
          v                     v
       HTTP 200              HTTP 401
          |                     |
          v                     v
    Continue Request       Basic Auth Prompt
          |
          v
     Target Website
```

The authentication process works as follows:

1. A user visits one of the protected websites.
2. Nginx sends an internal authentication subrequest.
3. PHP checks the authentication cookie or HTTP Basic credentials.
4. Redis validates the one-time verification code or existing token.
5. If authentication succeeds, PHP returns HTTP 200.
6. Nginx forwards the original request to the application.
7. If authentication fails, Nginx returns HTTP 401 and requests credentials from the browser.

After successful authentication, PHP issues a shared-domain cookie.

Because all websites use subdomains of `example.com`, the browser can send the same cookie to all four websites.

## 3. Creating a Shared PHP Authentication Service

Instead of copying authentication code into every project, create a shared directory:

```text
/data/common/
├── auth.php
└── auth.conf.php
```

The PHP authentication script is executed only through Nginx's internal authentication endpoint.

### 3.1 Validate Allowed Domains

The authentication service should only process requests from explicitly authorized hostnames.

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

Do not include `https://` in the hostname list. The HTTP Host header contains a hostname, not a URL scheme.

If nonstandard ports are used, normalize and validate the hostname separately.

### 3.2 Load Redis Configuration

Keep Redis credentials outside the authentication script:

```php
$config = require __DIR__ . '/auth.conf.php';
```

Connect to Redis with a timeout and handle connection failures:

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

A Redis failure should return HTTP 503 rather than silently allowing access.

### 3.3 Support Basic and Token Authentication

The authentication service supports two authentication types.

**Basic authentication**

The browser sends a username and one-time verification code.

PHP retrieves the corresponding verification code from Redis and validates:

- Whether the code exists.
- Whether it has expired.
- Whether the submitted code matches.
- Whether the code has already been consumed.

**Token authentication**

After successful verification, PHP generates a random token and stores it in Redis.

The browser receives the token inside an HTTP-only cookie.

Subsequent requests use the cookie instead of submitting the verification code again.

A simplified token generation example:

```php
$authtoken = bin2hex(random_bytes(32));

$redis->hSet(
    'authtoken',
    $username,
    $authlog . ',' . $authtoken
);
```

Use `random_bytes()` instead of generating tokens from timestamps, IP addresses, or verification codes.

For comparisons, use:

```php
hash_equals($storedToken, $submittedToken);
```

This avoids PHP's loose string comparison problems and reduces timing-related information leakage.

### 3.4 Protect the Authentication Cookie

The cookie should be configured with appropriate security attributes:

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

Important settings:

- `Secure`: Only transmit the cookie over HTTPS.
- `HttpOnly`: Prevent JavaScript from reading the cookie.
- `SameSite=Lax`: Provides additional protection against cross-site request forgery.
- `Domain`: Allows the cookie to be shared across the protected subdomains.

Use the parent domain only when all protected websites are under the same trusted domain.

## 4. Adding IP Binding to Authentication Tokens

A valid token should not automatically be trusted if it is used from a different IP address.

When issuing a token, store the login IP in Redis:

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

During subsequent token validation, compare the stored IP with the current request IP.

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

If the IP address changes, the existing token is revoked and the user must authenticate again.

### Important considerations

Strict IP matching provides additional protection against stolen-cookie replay, but it can cause problems for users whose public IP changes frequently.

For example:

- Switching between Wi-Fi and mobile networks.
- Using mobile hotspots.
- Changing IPv6 addresses.
- Connecting through different VPN endpoints.

An IPv4 `/24` subnet comparison is a possible compatibility option, but it weakens the binding and does not solve IPv6 address changes.

For a security-sensitive internal system, strict matching is a reasonable starting point when users have stable network addresses.

Also, never trust an arbitrary client-provided `X-Real-IP` header. Nginx must overwrite it with a verified client address.

If a CDN or load balancer is used, configure Nginx's real IP module with trusted proxy addresses first.

## 5. Improving WeChat Verification Code Generation

The original verification code generation logic was:

```php
$pwd = mt_rand(100000, 999999);

Redis::hset(
    'authcode',
    $result->phone,
    "$time,$pwd"
);
```

There are several problems with this implementation.

1. `mt_rand()` is not suitable for generating security-sensitive verification codes.
2. There is no rate limiting.
3. Repeated requests can overwrite existing codes.
4. Phone number formats may differ between code generation and authentication.

A safer implementation is:

```php
$phone = trim((string)($result->phone ?? ''));

if (!preg_match('/^1[3-9]\d{9}$/', $phone)) {
    return;
}

$time = time();

// Prevent repeated code generation within 30 seconds.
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

// Generate a cryptographically secure code.
$pwd = (string) random_int(100000, 999999);

// Store the code and timestamp.
Redis::hset('authcode', $phone, "$time,$pwd");

// Send the verification code through WeChat.
```

This improves randomness and prevents frequent code replacement.

The rate limit shown here is a basic example. Production systems should also consider atomic Redis operations and limits per user and source IP.

The phone number format must remain consistent between WeChat code generation and browser authentication.

## 6. Creating a Shared Nginx Authentication Configuration

The existing Nginx configuration files are stored in:

```text
/etc/nginx/conf.d/
```

Rather than placing authentication directives in every website configuration, create a reusable Nginx snippet.

There are two possible locations:

```text
/etc/nginx/snippets/wechat_auth.conf
```

Or:

```text
/etc/nginx/conf.d/snippets/wechat_auth.conf
```

The second location is also suitable if the main Nginx configuration only includes:

```nginx
include /etc/nginx/conf.d/*.conf;
```

This wildcard does not recursively load files inside subdirectories.

### 6.1 Create the Shared Configuration

Create:

```text
/etc/nginx/conf.d/snippets/wechat_auth.conf
```

Example:

```nginx
# Enable authentication for protected requests.
auth_request /internal-wechat-auth;

# Forward the cookie generated by PHP.
auth_request_set $auth_cookie $upstream_http_set_cookie;
add_header Set-Cookie $auth_cookie always;

# Return a browser Basic Authentication challenge.
error_page 401 = @wechat_auth_401;

location @wechat_auth_401 {
    add_header Set-Cookie $auth_cookie always;
    add_header WWW-Authenticate 'Basic realm="example.com"' always;

    return 401;
}

# Internal authentication endpoint.
location = /internal-wechat-auth {
    internal;

    fastcgi_pass 127.0.0.1:9002;

    include fastcgi_params;

    fastcgi_param SCRIPT_FILENAME /data/common/auth.php;
    fastcgi_param HTTP_HOST $host;
    fastcgi_param HTTP_COOKIE $http_cookie;
    fastcgi_param HTTP_AUTHORIZATION $http_authorization;

    # Always use the address determined by Nginx.
    fastcgi_param HTTP_X_REAL_IP $remote_addr;

    fastcgi_pass_request_body off;
    fastcgi_param CONTENT_LENGTH "";
}
```

The internal location is protected by the `internal` directive, preventing direct external access to the authentication endpoint.

The PHP script must return:

- HTTP 200 when authentication succeeds.
- HTTP 401 when authentication fails.
- HTTP 503 when the authentication backend is unavailable.

The `auth_request_set` directive captures the `Set-Cookie` header from the authentication subrequest so that Nginx can forward it to the browser.

The named error location explicitly returns the Basic Authentication challenge.

Avoid blindly deleting the authentication cookie in every Nginx 401 handler. Cookie invalidation should be controlled by the authentication service to prevent conflicting responses during concurrent requests.

## 7. Integrating Authentication into Existing Websites

Consider the existing Nginx configuration for:

```text
backend.example.com
```

The PHP-FPM service listens on:

```text
127.0.0.1:9002
```

The website uses:

```text
/var/www/backend.example.com/public
```

The HTTPS server block can be modified as follows:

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

    # Shared authentication configuration.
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

The existing PHP-FPM configuration remains unchanged.

The shared authentication snippet can be included in the HTTPS server blocks of all four websites:

```nginx
include /etc/nginx/conf.d/snippets/wechat_auth.conf;
```

This keeps authentication logic independent of the individual applications.

The existing `upstream laravels` configuration can remain unchanged. Authentication is performed at the Nginx entry point before requests reach the application.

## 8. Deployment Steps

### Step 1: Create the Shared Directories

```bash
mkdir -p /etc/nginx/conf.d/snippets
mkdir -p /data/common
```

### Step 2: Place the Authentication Files

Make sure these files exist:

```text
/data/common/auth.php
/data/common/auth.conf.php
/etc/nginx/conf.d/snippets/wechat_auth.conf
```

Ensure the PHP-FPM user can read the PHP files and configuration, while Redis credentials remain inaccessible to unauthorized users.

### Step 3: Include the Shared Configuration

Add the following line inside the HTTPS server block of each protected website:

```nginx
include /etc/nginx/conf.d/snippets/wechat_auth.conf;
```

Do not add it to the top-level Nginx configuration outside an HTTP or server context.

### Step 4: Verify Nginx Support

Check whether the Nginx authentication request module is available:

```bash
nginx -V 2>&1 | grep -o with-http_auth_request_module
```

### Step 5: Validate and Reload

```bash
nginx -t
```

If the configuration is valid:

```bash
nginx -s reload
```

### Step 6: Test Authentication

Test the following scenarios:

1. Visit a protected website without a cookie.
2. Confirm that the browser requests Basic Authentication credentials.
3. Enter the phone number and WeChat verification code.
4. Confirm that the PHP service validates the code.
5. Confirm that the browser receives the authentication cookie.
6. Open another protected subdomain.
7. Confirm that the existing cookie is accepted without another login.

Also test expired verification codes, invalid codes, expired tokens, IP changes, and Redis connection failures.

## 9. Important Security and Reliability Considerations

Before using this architecture in production, several details deserve additional attention.

### Concurrent verification requests

A browser may request HTML, JavaScript, CSS, and images simultaneously.

If the same Basic credentials are sent with several requests, multiple authentication subrequests may attempt to consume the same one-time code.

A simple `HGET` followed by `HDEL` is not an atomic operation.

Use a Redis Lua script or another atomic compare-and-delete operation to ensure that a verification code can only be consumed once.

Also avoid clearing a newly issued cookie because another concurrent request failed to consume the same code.

### Rate limiting

Limit failed authentication attempts by username and source IP.

Use Redis counters with expiration periods, and avoid allowing attackers to repeatedly overwrite valid verification codes.

### Token expiration

Define token expiration explicitly in Redis and in the browser cookie.

The application should reject expired tokens even if a cookie is still present.

### Session management

The example stores one token per username in Redis.

This means a new login can invalidate an existing session for the same user.

If multiple devices or simultaneous sessions are required, use independent session identifiers rather than one token per username.

### Authentication bypass exceptions

Some applications may contain public endpoints such as:

- Payment callbacks
- Webhooks
- External API callbacks
- Health checks

These endpoints should be handled explicitly.

If an exception is necessary, configure it narrowly and verify that it does not expose sensitive application resources.

### Static resource protection

By default, `auth_request` checks protected requests, including static resources.

This is important when exported files, reports, and administrative resources must not be publicly accessible.

Avoid disabling authentication for all static files without checking whether they contain sensitive information.

## Conclusion

Nginx `auth_request` provides a clean way to centralize authentication across multiple websites.

By combining Nginx, PHP, Redis, and WeChat verification codes, it is possible to protect several existing applications without introducing authentication logic into every project.

The key design principles are:

- Authenticate requests at the Nginx gateway.
- Keep PHP authentication logic in one shared location.
- Use Redis for temporary verification codes and session tokens.
- Generate tokens with cryptographically secure random numbers.
- Protect cookies with Secure, HttpOnly, and SameSite attributes.
- Validate client IP addresses through trusted proxy configuration.
- Handle concurrency, rate limiting, and session expiration explicitly.

This architecture is particularly useful for internal management systems and multiple applications sharing the same parent domain.