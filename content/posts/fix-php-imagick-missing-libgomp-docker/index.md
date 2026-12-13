+++
title = "Fixing Missing libgomp.so.1 When Loading PHP Imagick in Docker"
slug = "fix-php-imagick-missing-libgomp-docker"
date = 2026-12-13T10:30:00+08:00
lastmod = 2026-12-13T10:30:00+08:00
description = "Learn how to fix PHP Imagick startup warnings caused by a missing libgomp.so.1 library in Alpine-based Docker images, understand why Composer triggers the warning, and inspect PHP extension dependencies."
categories = ["Development"]
tags = ["PHP", "Docker", "Alpine", "Imagick", "Composer"]

toc = true

image = "cover.png"
image_alt = "Fixing PHP Imagick startup errors caused by missing libgomp.so.1 in Docker"

+++

# Fixing Missing libgomp.so.1 When Loading PHP Imagick in Docker

When building a PHP Docker image, you may successfully install the Imagick extension through PECL but encounter the following warning when running PHP commands:

```text
PHP Warning: PHP Startup: Unable to load dynamic library 'imagick'

Error loading shared library libgomp.so.1:
No such file or directory
(needed by /usr/local/lib/php/extensions/no-debug-non-zts-20170718/imagick.so)
```

This does not necessarily mean that the Imagick extension failed to compile. Instead, it indicates that a required system-level shared library is missing at runtime.

This article uses PHP 7.2 and Alpine Linux 3.12 as an example to explain the cause and how to fix it.

## 1. Understanding the Error

The most important part of the error message is:

```text
Error loading shared library libgomp.so.1:
No such file or directory
```

`libgomp.so.1` is the GNU OpenMP runtime library provided by the GCC toolchain. It implements OpenMP support for parallel computing.

Imagick is a PHP extension that provides an interface to ImageMagick. Depending on how ImageMagick was built, it may use OpenMP for parallel image processing.

If Imagick or one of its dependent ImageMagick libraries requires OpenMP, the dynamic linker may need `libgomp.so.1` to load the extension.

When this library is missing, PHP cannot successfully load Imagick.

Note that not every ImageMagick build depends on libgomp. Always verify the actual shared-library dependencies before adding runtime packages.

## 2. Why Does Compilation Succeed but Runtime Loading Fail?

A typical PHP Dockerfile separates dependencies into two categories:

- Build dependencies: Required to compile PHP extensions.
- Runtime dependencies: Required to load and execute the compiled extensions.

For example:

```dockerfile
RUN apk add --no-cache --virtual .build-deps \
    $PHPIZE_DEPS \
    imagemagick-dev \
    openssl-dev \
    linux-headers
```

The `.build-deps` virtual package groups tools and development libraries required during compilation.

After installing the PHP extensions, the Dockerfile may execute:

```dockerfile
RUN apk del .build-deps
```

This is where the problem can occur.

Some runtime libraries may have been installed indirectly as dependencies of build packages. If they are not explicitly retained as runtime dependencies, removing `.build-deps` can also remove libraries required by the compiled extensions.

The result is:

1. The Imagick extension compiles successfully.
2. The `imagick.so` file remains in the image.
3. A required runtime library, such as `libgomp.so.1`, is missing.
4. PHP fails to load Imagick during startup.

This is a common mismatch between build-time and runtime dependencies.

## 3. Why Does Composer Install Also Trigger the Warning?

You may notice the same warning when running:

```bash
composer install --no-dev --optimize-autoloader
```

This happens because Composer is a PHP application.

When you execute Composer, PHP CLI starts first and runs the Composer script:

```bash
php /usr/local/bin/composer install --no-dev --optimize-autoloader
```

Before executing the application code, PHP reads its configuration files, including extension configuration files in the `conf.d` directory.

For example:

```ini
extension=imagick
```

If Imagick was enabled using `docker-php-ext-enable`, PHP will attempt to load `imagick.so` whenever PHP starts.

Therefore, even if Composer is performing an operation unrelated to image processing, PHP will still try to load Imagick.

The Composer options do not change this behavior:

- `--no-dev` skips development dependencies.
- `--optimize-autoloader` optimizes Composer's autoloader.

Neither option prevents PHP from loading enabled extensions.

## 4. Fix: Install libgomp as a Runtime Dependency

If you confirm that `imagick.so` or one of its ImageMagick dependencies requires `libgomp.so.1`, the fix is straightforward.

Add `libgomp` to the runtime package installation section of your Dockerfile:

```dockerfile
RUN apk add --no-cache \
    tzdata \
    bash \
    curl \
    imagemagick \
    libgomp
```

If your Dockerfile already contains a runtime dependency list, simply add:

```dockerfile
libgomp
```

For example:

```dockerfile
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

Because `libgomp` is installed independently of `.build-deps`, it will remain available after the build dependencies are removed.

## 5. Checking Runtime Dependencies of Other PHP Extensions

Imagick is not the only PHP extension that can encounter missing runtime libraries.

Other extensions installed through PECL or `docker-php-ext-install` may also depend on external shared libraries.

For example:

| PHP Extension | Related Runtime Dependencies |
|---|---|
| gd | freetype, libjpeg-turbo, libpng |
| imagick | ImageMagick libraries and their actual dependencies |
| memcached | libmemcached and potentially SASL libraries |
| xsl | libxslt, libxml2 |
| gmp | gmp |
| zip | libzip, zlib |
| swoole | Check dependencies such as libstdc++ when required |
| mongodb | Check actual OpenSSL and other linked dependencies |
| redis | Check actual linked libraries |

These are reference dependencies, not a requirement to install every listed package unconditionally.

For example, installing `openssl-dev` during compilation does not automatically mean an additional OpenSSL runtime package is needed. Check the actual shared-library dependencies first.

## 6. How to Check for Missing Shared Libraries

After building the Docker image, use `ldd` to inspect the dynamic dependencies of PHP extensions.

### 6.1 Inspect All PHP Extensions

```bash
docker run --rm your-php-image sh -c \
"find /usr/local/lib/php/extensions -name '*.so' -exec ldd {} \;"
```

If a shared library is missing, the output may contain:

```text
libgomp.so.1 => not found
```

To display only missing dependencies:

```bash
docker run --rm your-php-image sh -c \
"find /usr/local/lib/php/extensions -name '*.so' -exec ldd {} \; | grep 'not found'"
```

If there is no output, the check did not find any missing shared-library dependencies.

Note that Alpine Linux uses musl libc. Run `ldd` inside the container rather than relying on the host system's `ldd`.

### 6.2 Inspect the Imagick Extension

```bash
docker run --rm your-php-image sh -c \
"ldd /usr/local/lib/php/extensions/no-debug-non-zts-20170718/imagick.so"
```

You can also check whether the library exists:

```bash
docker run --rm your-php-image sh -c \
"find /usr/lib -name 'libgomp.so*'"
```

### 6.3 Verify PHP Extensions

Run:

```bash
docker run --rm your-php-image php -m
```

To check Imagick specifically:

```bash
docker run --rm your-php-image php -r \
"var_dump(extension_loaded('imagick'));"
```

If the result is:

```text
bool(true)
```

Imagick has been successfully loaded.

## 7. Dockerfile Best Practices

When building PHP Docker images, always distinguish between build dependencies and runtime dependencies.

Recommended practices:

1. Group compilation tools and development packages in a `.build-deps` virtual package.
2. Install required runtime libraries independently instead of relying on build tools to provide them indirectly.
3. Verify that PHP extensions still load after removing `.build-deps`.
4. Use `ldd` to inspect the shared-library dependencies of PHP extensions.
5. Use `php -m` to verify that extensions load correctly.

For further image optimization, consider using a multi-stage Docker build to separate the extension compilation environment from the final runtime image.

## Conclusion

An Imagick loading error in a PHP Docker image does not necessarily indicate a compilation failure. It may simply mean that a required runtime shared library is missing.

In this example, the missing dependency is `libgomp.so.1`.

The reason Composer triggers the same warning is that PHP CLI loads enabled extensions before executing Composer. The warning is therefore unrelated to Composer's dependency installation options or application logic.

The correct solution is not to modify Composer parameters, but to ensure that all required runtime libraries remain available after build dependencies are removed.

**Successful compilation does not guarantee a complete runtime environment. Inspecting shared-library dependencies is essential when troubleshooting PHP extensions in Docker.**