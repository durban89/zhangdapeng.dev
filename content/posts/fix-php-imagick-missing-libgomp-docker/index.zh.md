+++
title = "解决 Docker 中 PHP Imagick 扩展缺少 libgomp.so.1 的问题"
slug = "fix-php-imagick-missing-libgomp-docker"
date = 2026-12-13T10:30:00+08:00
lastmod = 2026-12-13T10:30:00+08:00
description = "解决 PHP Docker 镜像中 Imagick 扩展因缺少 libgomp.so.1 无法加载的问题，并介绍 Composer 启动警告的原因及 PHP 扩展动态库依赖检查方法。"
categories = ["Development"]
tags = ["PHP", "Docker", "Alpine", "Imagick", "Composer"]

toc = true

image = "cover.png"
image_alt = "Fixing PHP Imagick startup errors caused by missing libgomp.so.1 in Docker"
+++

# 解决 Docker 中 PHP Imagick 扩展缺少 libgomp.so.1 的问题

在使用 Docker 构建 PHP 运行环境时，如果通过 PECL 安装了 Imagick 扩展，但执行 PHP 命令时出现以下警告：

```text
PHP Warning: PHP Startup: Unable to load dynamic library 'imagick'

Error loading shared library libgomp.so.1:
No such file or directory
(needed by /usr/local/lib/php/extensions/no-debug-non-zts-20170718/imagick.so)
```

这并不意味着 Imagick 扩展没有编译成功，而是扩展运行时依赖的系统动态链接库缺失。

本文以 PHP 7.2 + Alpine 3.12 为例，分析问题原因并介绍正确的解决方法。

## 1. 问题原因

错误信息中最重要的部分是：

```text
Error loading shared library libgomp.so.1:
No such file or directory
```

`libgomp.so.1` 是 GNU OpenMP 运行时库，由 GCC 工具链提供，主要用于支持 OpenMP 多线程并行计算。

Imagick 是 PHP 与 ImageMagick 之间的扩展接口，而 ImageMagick 在编译时可能启用了 OpenMP 支持。

当 Imagick 或其依赖的 ImageMagick 动态库需要使用 OpenMP 时，就可能产生对 `libgomp.so.1` 的动态链接依赖。

如果运行环境中缺少这个库，PHP 就无法正常加载 Imagick 扩展。

需要注意：并不是所有 ImageMagick 构建都依赖 libgomp，是否需要安装应以实际动态链接依赖为准。

## 2. 为什么编译成功，运行时却报错？

在 Dockerfile 中，通常会将依赖分成两类：

- 编译依赖：用于编译 PHP 扩展。
- 运行依赖：用于 PHP 运行时加载已经编译好的扩展。

例如：

```dockerfile
RUN apk add --no-cache --virtual .build-deps \
    $PHPIZE_DEPS \
    imagemagick-dev \
    openssl-dev \
    linux-headers
```

这里安装的 `.build-deps` 是一个虚拟依赖组，主要用于编译 PHP 扩展。

编译完成后，Dockerfile 通常会执行：

```dockerfile
RUN apk del .build-deps
```

问题就在这里。

如果某个运行时动态库只通过编译依赖间接安装，而没有被明确声明为运行依赖，那么清理编译依赖时，就可能将它一并移除。

最终导致：

1. Imagick 扩展已经成功编译。
2. `imagick.so` 文件仍然存在。
3. 运行环境缺少 `libgomp.so.1`。
4. PHP 启动时无法加载 Imagick。

这就是典型的编译环境与运行环境依赖不一致问题。

## 3. 为什么执行 Composer install 也会出现警告？

有时即使只是执行：

```bash
composer install --no-dev --optimize-autoloader
```

也会看到 Imagick 加载失败的警告。

这是因为 Composer 本身是一个 PHP 应用程序。

执行 Composer 时，实际上需要先启动 PHP CLI 解释器：

```bash
php /usr/local/bin/composer install --no-dev --optimize-autoloader
```

PHP 启动时会先读取 PHP 配置文件以及 `conf.d` 目录中的扩展配置。

例如：

```ini
extension=imagick
```

如果 Imagick 已经通过 `docker-php-ext-enable` 启用，那么 PHP CLI 在执行 Composer 代码之前，就会尝试加载 `imagick.so`。

因此，即使 Composer 当前执行的任务与图片处理完全无关，也会出现这个警告。

`--no-dev` 只表示不安装 Composer 开发依赖，`--optimize-autoloader` 用于优化自动加载器。

这两个参数都不会阻止 PHP 加载已经启用的扩展。

## 4. 解决方法：添加 libgomp 运行时依赖

如果确认 `imagick.so` 或 ImageMagick 相关动态库依赖 `libgomp.so.1`，解决方法很简单。

在 Dockerfile 的运行时依赖安装部分添加：

```dockerfile
RUN apk add --no-cache \
    tzdata \
    bash \
    curl \
    imagemagick \
    libgomp
```

如果原有 Dockerfile 已经有完整的运行时依赖列表，只需要增加：

```dockerfile
libgomp
```

例如：

```dockerfile
# 安装运行时依赖
RUN apk add --no-cache \
    freetype \
    libjpeg-turbo \
    libpng \
    libxml2 \
    libxslt \
    gmp \
    imagemagick \
    libgomp \
    libmemcached-libs \
    libzip \
    zlib \
    openssl
```

这样，即使后面执行：

```dockerfile
apk del .build-deps
```

`libgomp` 仍然会作为独立的运行时依赖保留。

## 5. 检查其他 PHP 扩展的运行时依赖

除了 Imagick，其他通过 PECL 或 `docker-php-ext-install` 安装的扩展也可能存在类似问题。

例如：

| PHP 扩展 | 相关运行时依赖 |
|---|---|
| gd | freetype、libjpeg-turbo、libpng |
| imagick | ImageMagick 动态库及其实际依赖 |
| memcached | libmemcached、可能存在的 SASL 依赖 |
| xsl | libxslt、libxml2 |
| gmp | gmp |
| zip | libzip、zlib |
| swoole | 根据实际链接结果检查 libstdc++ 等依赖 |
| mongodb | 根据实际链接结果检查 OpenSSL 等依赖 |
| redis | 根据实际链接结果检查实际链接库 |

这里需要注意，并不是所有扩展都需要额外安装对应的开发包或运行库。

例如，`openssl-dev` 是编译依赖，不代表运行时一定需要额外安装某个 OpenSSL 包。应根据扩展实际链接的共享库判断。

## 6. 如何检查动态库是否缺失？

Docker 镜像构建完成后，可以通过 `ldd` 检查 PHP 扩展的动态链接依赖。

### 6.1 检查所有 PHP 扩展

```bash
docker run --rm your-php-image sh -c \
"find /usr/local/lib/php/extensions -name '*.so' -exec ldd {} \;"
```

如果某个动态库缺失，通常会看到：

```text
libgomp.so.1 => not found
```

也可以只筛选缺失项：

```bash
docker run --rm your-php-image sh -c \
"find /usr/local/lib/php/extensions -name '*.so' -exec ldd {} \; | grep 'not found'"
```

如果没有输出，说明这次检查没有发现缺失的动态链接依赖。

注意：Alpine 使用 musl libc，检查时应使用容器内的 `ldd`，而不是直接使用宿主机的 `ldd`。

### 6.2 检查 Imagick 扩展

```bash
docker run --rm your-php-image sh -c \
"ldd /usr/local/lib/php/extensions/no-debug-non-zts-20170718/imagick.so"
```

也可以直接检查库文件：

```bash
docker run --rm your-php-image sh -c \
"find /usr/lib -name 'libgomp.so*'"
```

### 6.3 检查 PHP 扩展是否正常加载

```bash
docker run --rm your-php-image php -m
```

单独检查 Imagick：

```bash
docker run --rm your-php-image php -r \
"var_dump(extension_loaded('imagick'));"
```

如果返回：

```text
bool(true)
```

说明 Imagick 已经成功加载。

## 7. Dockerfile 的优化建议

对于 PHP Docker 镜像，建议始终明确区分编译依赖与运行依赖。

推荐遵循以下原则：

1. 编译依赖统一放入 `.build-deps` 虚拟包。
2. 运行时需要的动态库单独安装，不要依赖编译工具链间接提供。
3. 执行 `apk del .build-deps` 后，确保所有 PHP 扩展仍然可以正常加载。
4. 使用 `ldd` 检查所有扩展的动态链接依赖。
5. 使用 `php -m` 验证 PHP 扩展加载情况。

如果希望进一步优化镜像，可以考虑使用多阶段构建，将 PHP 扩展编译环境与最终运行环境完全分离。

## 总结

PHP Docker 镜像中出现 Imagick 无法加载的问题，不一定是 PHP 扩展编译失败，更可能是运行时缺少必要的系统动态链接库。

本例中的直接原因是缺少 `libgomp.so.1`。

Composer 执行时也出现相同警告，是因为 PHP CLI 在执行 Composer 之前就会加载已经启用的扩展，与 Composer 当前执行的业务逻辑无关。

因此，解决这类问题的关键不是修改 Composer 参数，而是确保 Docker 镜像在清理编译依赖之后，仍然保留所有 PHP 扩展需要的运行时动态库。

**编译成功不代表运行环境完整，检查动态链接依赖才是排查这类问题的关键。**