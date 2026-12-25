+++
title = "Laravel 13 现代依赖注入：使用原生属性简化 AppServiceProvider"
slug = "laravel-13-modern-dependency-injection"
date = 2026-12-26T12:00:00+08:00
lastmod = 2026-12-26T12:00:00+08:00
description = "探索 Laravel 13 和 PHP 8.5 中的现代依赖注入方式，使用 Config、Singleton 属性和 readonly class 简化服务注册代码，同时理解服务容器的延迟实例化机制。"
tags = ["Laravel", "PHP", "Dependency Injection", "PHP 8.5"]
categories = ["Laravel", "PHP"]

draft = false

toc = true

image = "cover.png"
image_alt = "Modern Laravel 13 dependency injection with PHP 8.5, Config and Singleton attributes, and readonly classes."

+++

# Laravel 13 现代依赖注入：使用原生属性简化 AppServiceProvider

在 Laravel 项目中，我们通常会在 `AppServiceProvider` 中注册各种服务。

例如：

```php
$this->app->singleton(QiniuSigner::class, function ($app) {
    return new QiniuSigner(
        config('qiniu.access'),
        config('qiniu.secret'),
    );
});
```

当项目不断发展，服务类越来越多时，`AppServiceProvider` 也会逐渐变得臃肿。

那么，这些服务注册是否真的有必要？

在 Laravel 13 和 PHP 8.5 的环境下，我们可以利用 Laravel 容器原生支持的属性注入功能，进一步简化服务类的定义和注册过程。

本文将从服务容器的性能机制开始，介绍如何使用 `#[Config]`、`#[Singleton]` 和 PHP `readonly class` 优化依赖注入代码。

## 1. AppServiceProvider 中注册服务会产生性能开销吗？

首先需要明确一个概念：

**在 Laravel 服务容器中注册服务，并不意味着立即创建服务实例。**

例如：

```php
$this->app->bind(
    ImageVisionService::class,
    ImageVisionService::class
);

$this->app->singleton(
    QiniuSigner::class,
    QiniuSigner::class
);
```

这两种注册方式通常只是向 Laravel 容器声明如何解析对应的类。

当应用实际需要这些服务时，容器才会执行实例化操作。

因此，即使在 `AppServiceProvider` 中注册了很多服务，也不意味着所有服务都会在应用启动时立即创建对象。

当然，注册操作本身并不是完全没有成本，但通常非常轻量。对于大多数 Laravel 应用来说，不应该仅仅因为服务注册数量较多，就认为应用性能会受到明显影响。

### 真正需要注意的情况

以下几种情况才更值得关注。

**1. 注册时直接创建实例**

```php
$this->app->instance(
    QiniuSigner::class,
    new QiniuSigner(
        config('qiniu.access'),
        config('qiniu.secret'),
    )
);
```

这里使用了 `new QiniuSigner()`，因此对象会在执行注册代码时立即创建，而不是等到容器需要它时才实例化。

**2. 在 Provider 的 boot() 方法中执行耗时操作**

```php
public function boot(): void
{
    // 不推荐在这里执行耗时的初始化操作
    // 例如远程 API 请求、复杂数据查询等
}
```

`boot()` 会在应用启动过程中执行。如果在这里进行大量数据库查询、网络请求或其他耗时操作，就可能直接影响应用启动时间。

**3. 在构造函数中执行副作用操作**

```php
class QiniuSigner
{
    public function __construct()
    {
        // 不推荐在构造函数中执行远程请求
    }
}
```

即使服务采用延迟实例化，如果构造函数中包含复杂操作，那么第一次解析这个服务时仍然可能产生明显的性能开销。

因此，优化重点不是一味减少服务注册，而是避免不必要的对象创建和初始化操作。

## 2. 使用 Laravel 原生 Config 属性注入

在传统写法中，如果服务类需要读取配置，我们通常会通过构造函数传入参数。

例如：

```php
class QiniuSigner
{
    public function __construct(
        private string $accessKey,
        private string $secretKey,
    ) {
    }
}
```

然后在 `AppServiceProvider` 中注册：

```php
$this->app->singleton(QiniuSigner::class, function ($app) {
    return new QiniuSigner(
        config('qiniu.access'),
        config('qiniu.secret'),
    );
});
```

这种方式没有问题，但每增加一个需要配置参数的服务，就可能需要增加相应的 Provider 绑定代码。

Laravel 提供了 `#[Config]` 属性，可以直接从配置中解析构造函数参数。

改造后的代码：

```php
use Illuminate\Container\Attributes\Config;

class QiniuSigner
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

现在，Laravel 容器在解析 `QiniuSigner` 时，会自动从对应的配置项中读取参数。

不再需要为这两个参数单独编写 Provider 闭包。

需要注意：

- `#[Config]` 依赖 Laravel 服务容器进行解析。
- 如果直接使用 `new QiniuSigner()`，不会触发 Laravel 容器的属性注入。
- 构造函数中的 `= ''` 是 PHP 参数默认值，并不意味着容器注入配置时遇到 `null` 就会自动使用这个默认值。
- 建议在配置文件中为相关配置提供合理的默认值，并在必要时进行配置验证。

例如 `config/qiniu.php`：

```php
return [
    'access' => env('QINIU_ACCESS_KEY', ''),
    'secret' => env('QINIU_SECRET_KEY', ''),
];
```

## 3. 使用 Singleton 属性声明单例服务

除了配置注入，Laravel 还提供了 `#[Singleton]` 属性。

在传统写法中，我们通常需要在 Provider 中声明：

```php
$this->app->singleton(
    QiniuSigner::class,
    QiniuSigner::class
);
```

而现在，可以直接在类上声明：

```php
use Illuminate\Container\Attributes\Singleton;

#[Singleton]
class QiniuSigner
{
    // ...
}
```

这样 Laravel 容器就会按照单例生命周期管理该服务。

也就是说，在同一个容器生命周期内，多次解析该服务会复用同一个实例。

结合前面的 `#[Config]`，可以进一步简化：

```php
use Illuminate\Container\Attributes\Config;
use Illuminate\Container\Attributes\Singleton;

#[Singleton]
class QiniuSigner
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

现在，这个类已经具备：

- 自动读取配置参数。
- 自动依赖注入。
- 自动使用单例生命周期。

对于这种简单的服务类，通常不再需要在 `AppServiceProvider` 中显式注册。

## 4. 使用 PHP readonly class 保证对象不可变

PHP 8.2 开始支持 `readonly class`。

如果一个服务对象在初始化之后不需要修改内部属性，那么可以直接将整个类声明为只读类。

例如：

```php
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

    // ...
}
```

这样可以避免对象初始化完成后再修改其属性。

对于配置类、签名服务、客户端配置对象等只需要保存初始化参数的服务来说，这种方式非常合适。

不过需要注意：

- `readonly class` 限制的是对象属性的重新赋值。
- 它并不意味着对象引用的所有内部对象都自动变成不可变对象。
- 它也不能自动保证服务的线程安全。
- 单例服务不应该保存当前请求或用户专属的可变状态，尤其是在 Octane 等常驻内存运行环境中。

## 5. 最终代码示例

将上面的几种方式结合起来，最终的服务类可以非常简洁：

```php
<?php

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

    // 签名相关业务逻辑
}
```

在其他服务中，可以直接通过构造函数注入：

```php
class ImageVisionService
{
    public function __construct(
        private QiniuSigner $signer,
    ) {
    }
}
```

也可以通过 Laravel 容器解析：

```php
$signer = app(QiniuSigner::class);
```

Laravel 会根据类上的属性声明处理对应的依赖注入和生命周期管理。

## 6. 是否应该完全取消 AppServiceProvider 中的服务注册？

并不是。

虽然 Laravel 的自动依赖注入和属性注入已经能够覆盖很多常见场景，但显式 Provider 注册仍然有它的价值。

以下情况仍然建议使用 `AppServiceProvider` 或专门的 Service Provider：

**1. 接口绑定具体实现**

```php
$this->app->bind(
    ImageRepositoryInterface::class,
    EloquentImageRepository::class
);
```

因为 Laravel 无法仅凭接口名称判断应该使用哪个具体实现。

**2. 同一个接口存在多个实现**

需要根据不同业务场景选择不同实现时，显式绑定通常更加清晰。

**3. 第三方 SDK 的复杂初始化**

例如需要组合多个配置项、执行特殊初始化逻辑或创建复杂客户端实例时，Provider 仍然是合适的位置。

**4. 需要动态决定服务实现**

如果服务实现依赖运行时条件，那么显式绑定可以提供更灵活的控制能力。

因此，更合理的做法是：

- 简单的具体类：优先使用自动依赖注入。
- 需要读取配置的服务：考虑使用 `#[Config]`。
- 生命周期为单例的服务：考虑使用 `#[Singleton]`。
- 不可变的服务对象：考虑使用 `readonly class`。
- 接口绑定、复杂初始化和动态实现：继续使用 Service Provider。

## 总结

Laravel 13 配合 PHP 8.5，可以让依赖注入代码变得更加简洁。

通过 `#[Config]`，我们不再需要为简单的配置参数注入编写大量 Provider 闭包。

通过 `#[Singleton]`，可以直接在类上声明服务的生命周期。

通过 `readonly class`，可以让只需要保存初始化状态的服务对象更加安全、清晰。

但需要记住：**减少 AppServiceProvider 中的代码，不等于减少应用的性能开销。**

Laravel 服务容器本身已经采用了延迟解析机制。真正值得优化的是不必要的实例化、构造函数中的副作用，以及应用启动阶段执行的耗时操作。

合理使用 Laravel 原生依赖注入功能，既能减少重复代码，也能让服务类的职责和生命周期更加明确。