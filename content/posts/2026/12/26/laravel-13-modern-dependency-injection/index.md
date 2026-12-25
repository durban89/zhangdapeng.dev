+++
title = "Modern Laravel 13 Dependency Injection: Simplifying AppServiceProvider with Native Attributes"
slug = "laravel-13-modern-dependency-injection"
date = 2026-12-26T12:00:00+08:00
lastmod = 2026-12-26T12:00:00+08:00
description = "Explore Laravel 13 service container performance, lazy instantiation, and how to simplify service registration using Config and Singleton attributes with PHP 8.5."
tags = ["Laravel 13", "PHP 8.5", "Dependency Injection", "Service Container", "PHP Attributes"]
categories = ["Laravel", "PHP"]

draft = false

toc = true

image = "cover.png"
image_alt = "Modern Laravel 13 dependency injection with PHP 8.5, Config and Singleton attributes, and readonly classes."
+++

# Modern Laravel 13 Dependency Injection: Simplifying AppServiceProvider with Native Attributes

## Introduction

In a growing Laravel application, it is common to register multiple services inside `AppServiceProvider`.

For example, a project might contain services for:

- Cloud storage authentication.
- Image moderation.
- External API integrations.
- Repository implementations.
- Business logic processing.

Traditionally, these services are registered manually using `$this->app->bind()` or `$this->app->singleton()`.

However, this raises an interesting question:

**Does registering dozens of services in AppServiceProvider affect the performance of API endpoints that never use those services?**

The short answer is no, not in any meaningful way.

Laravel's Service Container supports lazy instantiation. Registering a service does not necessarily mean creating its instance.

Furthermore, modern Laravel versions provide native PHP attributes that can simplify service configuration and reduce unnecessary registration code.

Let's explore this through a practical example.

## 1. Understanding the Performance Cost of Service Registration

Consider the following registration:

```php
$this->app->singleton(
    QiniuSigner::class,
    function (Application $app): QiniuSigner {
        return new QiniuSigner(
            (string) $app['config']->get('qiniu.access'),
            (string) $app['config']->get('qiniu.secret'),
        );
    }
);
```

When Laravel executes this registration, it stores the binding information in its service container.

It does not immediately execute the closure or create a `QiniuSigner` instance.

The actual object is created only when the service is resolved:

```php
$signer = app(QiniuSigner::class);
```

Or when another class requests it through constructor injection:

```php
class QiniuImageCensor
{
    public function __construct(
        private QiniuSigner $signer,
    ) {
    }
}
```

This is known as **Lazy Instantiation**.

### What happens when a service is never used?

If an API endpoint does not depend on `QiniuSigner`, Laravel does not need to instantiate it.

The registration itself only introduces a small amount of container configuration overhead.

For applications with dozens of ordinary service bindings, this cost is generally negligible.

### Where does the real performance cost come from?

The problem is usually not registration itself, but performing expensive operations too early.

For example:

**1. Creating instances immediately**

```php
$this->app->instance(
    QiniuSigner::class,
    new QiniuSigner()
);
```

The `new QiniuSigner()` expression executes immediately, regardless of whether the current request needs the service.

**2. Performing expensive operations inside boot()**

```php
public function boot(): void
{
    // Avoid unnecessary database queries here.
    // Avoid initializing external services prematurely.
}
```

The `boot()` method is executed during application bootstrapping. Expensive operations here can affect requests that do not need those services.

**3. Putting expensive initialization inside constructors**

Constructors should ideally focus on dependency assignment and lightweight initialization.

Database queries, network requests, and external SDK initialization should generally happen when the corresponding functionality is actually needed.

The important distinction is:

- Registering a service is inexpensive.
- Resolving a service creates an instance.
- Performing expensive operations during application startup can affect every request.

## 2. Traditional Service Registration

Let's use a real example involving Qiniu Cloud image moderation.

Initially, the `AppServiceProvider` might contain:

```php
$this->app->singleton(
    QiniuSigner::class,
    function (Application $app): QiniuSigner {
        return new QiniuSigner(
            (string) $app['config']->get('qiniu.access'),
            (string) $app['config']->get('qiniu.secret'),
        );
    }
);

$this->app->singleton(
    QiniuImageCensor::class,
    function (Application $app): QiniuImageCensor {
        return new QiniuImageCensor(
            $app->make(QiniuSigner::class),
            (string) $app['config']->get('qiniu.image_censor_api'),
        );
    }
);

$this->app->singleton(VisionHistoryRepository::class);

$this->app->singleton(ImageVisionService::class);
```

This implementation works perfectly well.

However, as the application grows, `AppServiceProvider` can become increasingly crowded with repetitive registration code.

For simple classes that Laravel can automatically resolve, these manual bindings may not be necessary.

## 3. Simplifying Dependency Injection with Automatic Resolution

Laravel can automatically resolve concrete classes through constructor injection.

For example:

```php
class ImageVisionService
{
    public function __construct(
        private VisionHistoryRepository $history,
        private QiniuImageCensor $censor,
    ) {
    }
}
```

As long as the dependencies are concrete classes with resolvable constructors, Laravel can instantiate them automatically.

You do not necessarily need to register every service manually.

For example, the following registrations:

```php
$this->app->singleton(VisionHistoryRepository::class);
$this->app->singleton(ImageVisionService::class);
```

can be removed if you do not specifically need singleton lifecycle behavior.

Laravel will resolve these classes through automatic dependency injection.

If singleton behavior is required, however, there are more convenient ways to declare it.

## 4. Using the Config Attribute

One of the useful features available in modern Laravel versions is the `#[Config]` attribute.

Instead of manually reading configuration values inside a service provider or calling the global `config()` helper inside the constructor, we can inject configuration values directly.

First, consider the traditional implementation:

```php
class QiniuSigner
{
    private string $accessKey;

    private string $secretKey;

    public function __construct(
        ?string $accessKey = null,
        ?string $secretKey = null,
    ) {
        $this->accessKey = $accessKey
            ?? (string) config('qiniu.access');

        $this->secretKey = $secretKey
            ?? (string) config('qiniu.secret');
    }
}
```

This approach works, but the class still depends on the global configuration helper.

With Laravel's `Config` attribute, the implementation becomes much cleaner:

```php
use Illuminate\Container\Attributes\Config;

class QiniuSigner
{
    public function __construct(
        #[Config('qiniu.access')]
        private string $accessKey,

        #[Config('qiniu.secret')]
        private string $secretKey,
    ) {
    }
}
```

Laravel automatically injects the corresponding configuration values when resolving the class through its service container.

This provides several advantages:

- No manual configuration lookup.
- No custom service provider closure.
- Clear configuration dependencies.
- Cleaner constructor implementation.
- Easier maintenance.

It also keeps the class independent of the global `config()` helper.

**Important:** The `#[Config]` attribute is applied when Laravel resolves the class through its container. Directly calling `new QiniuSigner()` does not trigger Laravel's automatic attribute injection.

If you need to instantiate the class manually in unit tests, provide the required constructor arguments explicitly.

## 5. Combining Singleton with Readonly Classes

We can take this one step further.

For a service that only stores application-level configuration and does not maintain mutable state, combining `#[Singleton]` with PHP's `readonly class` provides a clean implementation.

Here is the final version of `QiniuSigner`:

```php
<?php

declare(strict_types=1);

namespace App\Services;

use Illuminate\Container\Attributes\Config;
use Illuminate\Container\Attributes\Singleton;

#[Singleton]
readonly class QiniuSigner
{
    public function __construct(
        #[Config('qiniu.access')]
        private string $accessKey = '',

        #[Config('qiniu.secret')]
        private string $secretKey = '',
    ) {
    }
}
```

Let's understand the three important features.

### 5.1 #[Config]

```php
#[Config('qiniu.access')]
private string $accessKey = '';
```

Laravel injects the value from the specified configuration key when resolving the class through the container.

This eliminates the need for manual configuration injection inside `AppServiceProvider`.

The default value is useful when the container does not supply an argument. However, it should not be treated as a replacement for proper configuration validation.

Make sure your configuration file provides appropriate defaults:

```php
return [
    'access' => env('QINIU_ACCESS', ''),
    'secret' => env('QINIU_SECRET', ''),
];
```

### 5.2 #[Singleton]

```php
#[Singleton]
readonly class QiniuSigner
```

The `Singleton` attribute tells Laravel to manage the class as a singleton.

Once the container creates the instance, subsequent resolutions reuse the same instance within the application container's lifecycle.

This eliminates the need to manually write:

```php
$this->app->singleton(QiniuSigner::class);
```

### 5.3 readonly class

```php
readonly class QiniuSigner
```

PHP's readonly class feature makes instance properties immutable after initialization.

This is particularly useful for services that only hold configuration values or other immutable application-level data.

It helps prevent accidental state modifications.

However, readonly does not automatically guarantee that every dependency or operation is thread-safe. You should still avoid storing request-specific data in application-wide singleton services.

## 6. Removing Unnecessary AppServiceProvider Bindings

After introducing the attributes, the original registration can be removed:

```php
$this->app->singleton(
    QiniuSigner::class,
    function (Application $app): QiniuSigner {
        return new QiniuSigner(
            (string) $app['config']->get('qiniu.access'),
            (string) $app['config']->get('qiniu.secret'),
        );
    }
);
```

There is no need to keep this registration solely for configuring `QiniuSigner`.

Laravel can resolve the class automatically and inject its configuration through `#[Config]`.

The consuming service can continue using constructor injection:

```php
class QiniuImageCensor
{
    public function __construct(
        private QiniuSigner $signer,
    ) {
    }
}
```

When Laravel resolves `QiniuImageCensor`, it automatically resolves `QiniuSigner` as well.

The result is less configuration code and fewer manually maintained service bindings.

## 7. Considerations for Laravel Octane and Long-Running Processes

If your application uses Laravel Octane, LaravelS, or another long-running application server, singleton lifecycle management deserves additional attention.

Unlike traditional PHP-FPM, where the application is normally bootstrapped for each request, long-running workers can reuse the same application container across multiple requests.

This makes singleton services particularly useful for immutable application-level dependencies.

For example, `QiniuSigner` stores:

- Qiniu access key.
- Qiniu secret key.

These are application-level configuration values rather than request-specific information.

Therefore, reusing the same instance is generally appropriate.

However, avoid storing the following in a global singleton:

- Current authenticated user.
- Current HTTP request.
- Request-specific permissions.
- Mutable request-specific data.

Otherwise, information from one request could potentially leak into another request handled by the same worker.

**A good rule:** Singleton services should be stateless or contain only stable application-level state.

## 8. When Should You Still Use AppServiceProvider?

Native attributes and automatic dependency injection do not eliminate the need for service providers.

There are still situations where explicit registration is appropriate.

| Scenario | Recommended approach |
|---|---|
| Simple concrete service | Automatic dependency injection |
| Configuration injection | `#[Config]` |
| Stateless singleton service | `#[Singleton]` |
| Interface with multiple implementations | Explicit binding |
| Runtime-dependent implementation | Service provider |
| Complex third-party SDK initialization | Explicit binding or factory |
| Context-specific service lifecycle | Appropriate container lifecycle binding |

For example, when an interface has multiple implementations:

```php
interface StorageService
{
    public function upload(string $path): bool;
}
```

Laravel cannot always determine which implementation should be injected.

You should explicitly define the binding:

```php
$this->app->bind(
    StorageService::class,
    QiniuStorageService::class
);
```

This is where service providers remain valuable.

The goal is not to eliminate `AppServiceProvider`, but to avoid unnecessary manual configuration.

## 9. Best Practices Checklist

When organizing services in a Laravel 13 application, consider the following practices:

- [ ] Use automatic dependency injection for simple concrete classes.
- [ ] Use `#[Config]` to inject configuration values.
- [ ] Use `#[Singleton]` when a service genuinely needs singleton lifecycle behavior.
- [ ] Consider `readonly class` for immutable services.
- [ ] Keep constructors lightweight.
- [ ] Avoid unnecessary database queries or network requests during application bootstrapping.
- [ ] Avoid storing request-specific state in singleton services.
- [ ] Keep explicit service provider bindings for interfaces, complex factories, and special initialization requirements.
- [ ] Validate required environment configuration rather than relying solely on constructor defaults.

## Conclusion

Laravel's Service Container already handles lazy instantiation efficiently. Registering multiple services inside `AppServiceProvider` is generally not a meaningful performance concern.

However, as an application grows, reducing unnecessary registration code can make the architecture cleaner and easier to maintain.

With modern Laravel features such as `#[Config]` and `#[Singleton]`, combined with PHP 8.5's `readonly class`, many simple service registrations can be replaced with declarative class-level configuration.

The final `QiniuSigner` implementation demonstrates this approach:

```php
#[Singleton]
readonly class QiniuSigner
{
    public function __construct(
        #[Config('qiniu.access')]
        private string $accessKey = '',

        #[Config('qiniu.secret')]
        private string $secretKey = '',
    ) {
    }
}
```

Instead of maintaining configuration injection and singleton registration inside `AppServiceProvider`, the class now declares its own dependencies and lifecycle requirements.

**The real benefit is not just performance. It is simpler code, clearer dependencies, and less manual service container configuration.**