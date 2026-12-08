+++
title = "How to Connect Laravel to Redis in Docker"
slug = "laravel-connect-to-redis-in-docker"
date = 2026-12-08T13:00:00+08:00
lastmod = 2026-12-08T13:00:00+08:00
description = "Learn how to connect a Laravel application to Redis running in Docker, configure REDIS_HOST correctly, and troubleshoot Docker networking issues."
categories = ["Development"]
tags = ["Laravel", "Docker", "Redis", "PHP"]
draft = false

toc = true

image = "cover.png"
image_alt = "How to connect Laravel to Redis in Docker using Docker networking and REDIS_HOST configuration"
+++

When running Laravel and Redis in separate Docker containers, configuring the Redis connection correctly is essential.

A common question is whether you can simply set `REDIS_HOST=redis` in Laravel's `.env` file.

The answer is: **Yes, but only if Docker can resolve `redis` to the Redis container's IP address.**

This guide explains how Docker networking works, how to configure Laravel, and how to determine the correct value for `REDIS_HOST`.

## 1. How Laravel Connects to Redis in Docker

Docker containers communicate with each other through Docker networks.

For Laravel to connect to Redis using a container or service name, both containers must belong to the same user-defined Docker network.

For example:

```text
+-----------------------+
| Docker Network        |
|                       |
|  +----------------+   |
|  | Laravel        |   |
|  | PHP Container  |   |
|  +-------+--------+   |
|          |            |
|          | redis:6379 |
|          |            |
|  +-------v--------+   |
|  | Redis          |   |
|  | Container      |   |
|  +----------------+   |
|                       |
+-----------------------+
```

Docker provides internal DNS resolution for containers on user-defined networks.

If the Redis service is named `redis`, Laravel can use that name as its hostname.

## 2. Using Docker Compose

Docker Compose is the simplest way to run Laravel and Redis together.

Consider the following `compose.yaml`:

```yaml
services:
  laravel:
    build:
      context: .
    container_name: laravel-app
    depends_on:
      - redis
    networks:
      - app-network

  redis:
    image: redis:alpine
    container_name: redis
    networks:
      - app-network
    ports:
      - "6379:6379"

networks:
  app-network:
    driver: bridge
```

Both services belong to the same Docker network.

Because the Redis service is named `redis`, Docker automatically makes it accessible through the hostname `redis`.

You do not need to use the Redis container's IP address.

### Important: Service Name vs. Container Name

In Docker Compose, the service name is generally the recommended hostname for communication between containers.

For example:

```yaml
services:
  redis-cache:
    image: redis:alpine
```

In this case, Laravel should use:

```env
REDIS_HOST=redis-cache
```

The hostname must match the actual service name or another valid network alias.

## 3. Configuring Laravel's .env

Once the Docker network is configured, update the Laravel project's `.env` file.

```env
REDIS_CLIENT=phpredis

REDIS_HOST=redis
REDIS_PASSWORD=null
REDIS_PORT=6379

CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
```

Here is what each setting means:

| Variable | Description |
|---|---|
| `REDIS_CLIENT` | Redis client used by Laravel |
| `REDIS_HOST` | Redis service or container hostname |
| `REDIS_PASSWORD` | Redis authentication password |
| `REDIS_PORT` | Redis internal container port |
| `CACHE_STORE` | Cache storage driver |
| `SESSION_DRIVER` | Session storage driver |
| `QUEUE_CONNECTION` | Queue connection driver |

**Important:** Use the Redis container's internal port (`6379`), not necessarily the port exposed on the host machine.

For example, even if Docker maps Redis like this:

```yaml
ports:
  - "6380:6379"
```

Laravel should still use:

```env
REDIS_PORT=6379
```

This is because container-to-container communication uses the internal container port.

### Laravel Version Compatibility

Depending on your Laravel version, the cache configuration variable may differ.

For newer Laravel versions:

```env
CACHE_STORE=redis
```

For older Laravel versions:

```env
CACHE_DRIVER=redis
```

Make sure the variable matches the configuration supported by your Laravel application.

## 4. Installing a Redis Client in PHP

Laravel supports two common Redis clients:

- **PhpRedis:** A native PHP extension.
- **Predis:** A Redis client implemented in PHP.

### Option A: PhpRedis

Install and enable the Redis PHP extension in your PHP Docker image.

For example, with an official PHP image:

```dockerfile
RUN pecl install redis \
    && docker-php-ext-enable redis
```

Then configure Laravel:

```env
REDIS_CLIENT=phpredis
```

### Option B: Predis

Alternatively, install Predis through Composer:

```bash
composer require predis/predis
```

Then configure:

```env
REDIS_CLIENT=predis
```

Choose one client based on your PHP image and application requirements.

## 5. Connecting Containers Started with docker run

If you do not use Docker Compose and start containers independently, create a shared Docker network manually.

First, create a network:

```bash
docker network create app-network
```

Start Redis:

```bash
docker run -d \
  --name redis \
  --network app-network \
  redis:alpine
```

Start the Laravel container on the same network:

```bash
docker run -d \
  --name laravel-app \
  --network app-network \
  your-laravel-image
```

Now Laravel can connect using:

```env
REDIS_HOST=redis
REDIS_PORT=6379
```

The important requirement is that both containers belong to `app-network`.

## 6. How to Determine the Correct REDIS_HOST

You should not blindly assume that `REDIS_HOST=redis` will work.

The correct value depends on your Docker deployment.

| Deployment scenario | REDIS_HOST |
|---|---|
| Docker Compose service named `redis` | `redis` |
| Docker Compose service named `redis-cache` | `redis-cache` |
| Custom container name on the same user-defined network | Container name or network alias |
| Redis running on a remote server | Remote IP or hostname |
| Redis accessed through the Docker host | Host gateway address or `host.docker.internal`, depending on the platform |

### Scenario 1: Docker Compose

If your Compose configuration contains:

```yaml
services:
  redis:
    image: redis:alpine
```

Use:

```env
REDIS_HOST=redis
```

If the service is named `my-redis`:

```yaml
services:
  my-redis:
    image: redis:alpine
```

Use:

```env
REDIS_HOST=my-redis
```

### Scenario 2: Containers on Different Networks

If Laravel and Redis belong to different Docker networks, Docker's internal DNS will not automatically resolve the Redis service name across those networks.

The recommended solution is to connect both containers to a shared user-defined network.

For example:

```bash
docker network connect app-network redis
docker network connect app-network laravel-app
```

Alternatively, if you intentionally access Redis through the Docker host, configure the host gateway and use an appropriate hostname or gateway address.

On Linux, a common approach is:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

Then:

```env
REDIS_HOST=host.docker.internal
REDIS_PORT=6379
```

Make sure Redis is listening on an address reachable through the host and that firewall rules allow the connection. Do not expose Redis publicly without proper authentication and network restrictions.

## 7. Troubleshooting Redis Connections

If Laravel cannot connect to Redis, check the Docker network and hostname first.

### Step 1: Check Container Names and Networks

Run this command on the Docker host:

```bash
docker ps --format "table {{.Names}}\t{{.Networks}}"
```

Example output:

```text
NAMES          NETWORKS
laravel-app    app-network
redis          app-network
```

Both containers should share at least one network.

### Step 2: Test DNS Resolution

Enter the Laravel PHP container:

```bash
docker exec -it laravel-app sh
```

Then run:

```bash
getent hosts redis
```

If the hostname resolves, you should see an IP address similar to:

```text
172.18.0.3    redis
```

This confirms that the container can resolve the Redis hostname.

If `getent` is unavailable, use another available DNS lookup tool or a PHP-based connection test.

### Step 3: Test Redis Connectivity

If the PHP container has the Redis extension installed, you can test the connection directly:

```bash
php -r '
$r = new Redis();
$r->connect("redis", 6379);
echo $r->ping();
'
```

A successful response indicates that PHP can communicate with Redis.

### Step 4: Clear Laravel Configuration Cache

After changing `.env`, clear the configuration cache:

```bash
php artisan config:clear
```

If your application uses cached configuration in production, rebuild it when appropriate:

```bash
php artisan config:cache
```

### Common Errors

| Error | Possible cause |
|---|---|
| `getaddrinfo for redis failed` | Redis hostname cannot be resolved |
| `Connection refused` | Redis is unavailable or not listening on the target port |
| `Connection timed out` | Network connectivity or firewall issue |
| `NOAUTH Authentication required` | Redis password is missing or incorrect |
| `Class Redis not found` | PhpRedis extension is not installed or enabled |

## 8. Verify the Connection Through Laravel

Once the network and environment variables are configured, test Redis through Laravel Tinker.

Enter the Laravel container:

```bash
docker compose exec laravel php artisan tinker
```

Run the following PHP code:

```php
Illuminate\Support\Facades\Cache::store('redis')
    ->put('test_key', 'hello', 60);

Illuminate\Support\Facades\Cache::store('redis')
    ->get('test_key');
```

Expected result:

```php
"hello"
```

If Laravel returns `hello`, the Redis connection and cache operations are working correctly.

## Conclusion

Connecting Laravel to Redis in Docker is mainly a matter of configuring Docker networking and using the correct hostname.

Remember these key points:

1. Laravel and Redis must share a Docker network when using Docker's internal DNS.
2. `REDIS_HOST=redis` works when the Redis service or network alias is actually named `redis`.
3. Use the Redis container's internal port, usually `6379`, rather than the host's published port.
4. Make sure the PHP container has either PhpRedis or Predis installed.
5. Clear Laravel's configuration cache after changing environment variables.

**The most important rule is simple: `REDIS_HOST` should match the hostname that the Laravel container can actually resolve and reach.**