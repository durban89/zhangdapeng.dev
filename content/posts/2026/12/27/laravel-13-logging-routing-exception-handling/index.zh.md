+++
title = "Laravel 13：日志、路由与异常处理的现代化配置指南"
slug = "laravel-13-logging-routing-exception-handling"
date = 2026-12-27T17:30:00+08:00
lastmod = 2026-12-27T17:30:00+08:00
draft = false
description = "深入介绍 Laravel 13 的日志配置、旧版环境变量迁移、默认欢迎页面移除、API 与 Web 路由共存，以及统一异常响应处理。"
tags = ["Laravel", "Laravel 13", "PHP", "API", "日志管理", "异常处理"]
categories = ["Development"]

toc = true

image = "cover.png"
image_alt = "Laravel 13 tutorial cover illustrating modern logging, API and web routing, and custom JSON exception handling on a laptop"


+++

# Laravel 13：日志、路由与异常处理的现代化配置指南

在升级旧版 Laravel 项目或创建全新的 Laravel 13 项目时，有一些默认配置值得重新检查。

旧版环境变量、默认欢迎页面、路由匹配机制以及异常响应方式，可能已经无法满足现代应用的架构需求。

本文将围绕 Laravel 13 的几个重要配置展开介绍：

- 使用现代日志系统配置按天生成的日志文件。
- 替换已经过时的环境变量。
- 移除 Laravel 默认欢迎页面。
- 配置 API 和 Web 路由共存。
- 统一 API 异常响应格式，避免暴露内部调试信息。

## 1. 在 Laravel 13 中配置按日期生成的日志文件

Laravel 内置了 `daily` 日志通道，可以自动按照日期创建独立的日志文件。

默认生成的日志文件格式如下：

```text
storage/logs/laravel-2026-12-28.log
storage/logs/laravel-2026-12-29.log
storage/logs/laravel-2026-12-30.log
```

### 1.1 配置环境变量

首先修改项目根目录下的 `.env` 文件：

```dotenv
LOG_CHANNEL=daily
LOG_LEVEL=debug
LOG_DAILY_DAYS=14
```

各配置项的作用：

- `LOG_CHANNEL`：指定默认使用的日志通道。
- `LOG_LEVEL`：指定需要记录的最低日志级别。
- `LOG_DAILY_DAYS`：设置日志文件的保留天数。

### 1.2 检查 config/logging.php

确保 `daily` 通道配置正确：

```php
'daily' => [
    'driver' => 'daily',
    'path' => storage_path('logs/laravel.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'days' => env('LOG_DAILY_DAYS', 14),
    'replace_placeholders' => true,
],
```

如果希望通过 `stack` 通道统一管理多个日志通道，也可以使用以下配置：

```php
'stack' => [
    'driver' => 'stack',
    'channels' => explode(',', env('LOG_STACK', 'daily')),
    'ignore_exceptions' => false,
],
```

对应的 `.env` 配置：

```dotenv
LOG_CHANNEL=stack
LOG_STACK=daily
```

### 1.3 自定义每日日志文件名称

如果不希望使用 Laravel 默认的 `laravel-YYYY-MM-DD.log` 格式，也可以通过 Monolog 的 `RotatingFileHandler` 自定义文件名称。

例如，希望生成：

```text
storage/logs/2026-12-28.log
```

首先创建自定义日志处理类：

文件位置：`app/Logging/CustomizeDailyFilename.php`

```php
<?php

namespace App\Logging;

use Illuminate\Log\Logger;
use Monolog\Handler\RotatingFileHandler;

class CustomizeDailyFilename
{
    public function __invoke(Logger $logger): void
    {
        foreach ($logger->getHandlers() as $handler) {
            if ($handler instanceof RotatingFileHandler) {
                $handler->setFilenameFormat('{date}', 'Y-m-d');
            }
        }
    }
}
```

然后在 `config/logging.php` 的 `daily` 通道中注册 `tap`：

```php
'daily' => [
    'driver' => 'daily',
    'path' => storage_path('logs/laravel.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'days' => env('LOG_DAILY_DAYS', 14),
    'tap' => [
        \App\Logging\CustomizeDailyFilename::class,
    ],
    'replace_placeholders' => true,
],
```

通过调整 `setFilenameFormat()` 的参数，还可以实现不同的文件命名格式：

```php
// 生成 20261228.log
$handler->setFilenameFormat('{date}', 'Ymd');

// 生成 laravel-20261228.log
$handler->setFilenameFormat('{filename}-{date}', 'Ymd');

// 按月份创建目录
$handler->setFilenameFormat('{date}/{filename}', 'Y-m');
```

这样就可以根据项目的日志管理需求灵活调整文件名称。

### 1.4 多进程环境下的日志文件权限问题

在生产环境中，还有一个容易被忽略的问题：日志文件的所有权和读写权限。

例如，一个 Laravel 项目可能同时运行多个进程：

- PHP-FPM 使用 `www-data` 用户运行。
- Queue Worker 使用其他用户运行。
- 定时任务使用不同的系统用户运行。

如果当天的日志文件由其中一个进程首先创建，那么文件所有权通常会由该进程的用户决定。

其他进程在尝试写入时，就可能出现：

```text
Permission denied
```

建议采取以下措施：

1. 尽量统一应用进程的运行用户。
2. 确保日志目录具有正确的用户组和目录权限。
3. 必要时在 `daily` 通道中设置文件权限：

```php
'permission' => 0664,
```

需要注意，单纯设置文件权限并不能解决所有权限问题，还需要确保目录所有权和用户组配置正确。

## 2. 迁移旧版 Laravel 日志环境变量

一些较早的 Laravel 项目可能仍然使用以下环境变量：

```dotenv
APP_ENV=local
APP_DEBUG=true
APP_LOG=daily
APP_LOG_LEVEL=debug
LOG_SQL_QUERY=true
```

升级到 Laravel 13 时，建议重新检查这些配置。

### 2.1 新旧环境变量对照

| 旧版配置 | Laravel 13 标准配置 | 处理方式 |
|---|---|---|
| `APP_ENV` | `APP_ENV` | 保留 |
| `APP_DEBUG` | `APP_DEBUG` | 保留 |
| `APP_LOG` | `LOG_CHANNEL` | 替换 |
| `APP_LOG_LEVEL` | `LOG_LEVEL` | 替换 |
| `LOG_SQL_QUERY` | 自定义配置 | 删除或迁移 |
| 无 | `LOG_DAILY_DAYS` | 按需添加 |

推荐将 `.env` 修改为：

```dotenv
APP_ENV=local
APP_DEBUG=true

LOG_CHANNEL=daily
LOG_LEVEL=debug
LOG_DAILY_DAYS=14
```

现代 Laravel 使用 `LOG_CHANNEL` 和 `LOG_LEVEL` 管理日志，不应继续依赖旧版的 `APP_LOG` 和 `APP_LOG_LEVEL`。

### 2.2 LOG_SQL_QUERY 应该如何处理？

`LOG_SQL_QUERY` 并不是 Laravel 框架内置的环境变量。

它通常是旧项目中自行实现的 SQL 日志开关，例如在 `AppServiceProvider` 或其他服务提供者中读取环境变量，然后决定是否注册 SQL 监听器。

如果项目已经不需要 SQL 日志功能，可以直接删除该配置。

如果仍然需要记录 SQL，可以使用 Laravel 提供的 `DB::listen()`。

首先在 `config/database.php` 中添加自定义配置：

```php
'log_sql_query' => env('LOG_SQL_QUERY', false),
```

然后在 `AppServiceProvider` 中注册监听器：

```php
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

public function boot(): void
{
    if (! config('database.log_sql_query')) {
        return;
    }

    DB::listen(function (QueryExecuted $query): void {
        Log::channel('daily')->debug('SQL Query', [
            'sql' => $query->sql,
            'bindings' => $query->bindings,
            'time' => $query->time . 'ms',
        ]);
    });
}
```

这种方式可以将环境变量的读取集中在配置文件中，避免在业务代码中直接调用 `env()`。

另外，生产环境开启 SQL 日志时需要注意，SQL 参数可能包含敏感信息，而且记录所有 SQL 也可能导致日志文件快速增长。

## 3. 移除 Laravel 默认欢迎页面

新创建的 Laravel 项目默认包含一个欢迎页面。

如果项目主要用于提供 API 服务，那么这个默认页面通常没有实际意义。

默认路由一般位于：

`routes/web.php`

代码如下：

```php
Route::get('/', function () {
    return view('welcome');
});
```

根据项目架构，可以删除或替换这个路由。

### 3.1 删除默认欢迎页面路由

如果项目不需要对外提供首页，可以直接删除默认根路由。

确认没有其他路由引用该视图后，还可以删除：

```text
resources/views/welcome.blade.php
```

### 3.2 根路径返回 JSON

如果希望访问网站根路径时返回简单的 API 状态信息，可以修改为：

```php
Route::get('/', function () {
    return response()->json([
        'status' => 'ok',
    ]);
});
```

如果根路径不需要对外提供服务，也可以直接返回 404：

```php
Route::get('/', function () {
    abort(404);
});
```

### 3.3 彻底关闭 Web 路由加载

如果项目完全不需要提供 Web 页面，只保留 API 接口，可以在 `bootstrap/app.php` 中移除 Web 路由注册。

例如：

```php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
    )
    ->create();
```

如果不需要 Laravel 默认的健康检查页面，也可以移除：

```php
health: '/up',
```

不过，如果服务器监控或负载均衡依赖该健康检查接口，则建议保留。

## 4. 配置 API 指定域名路由

Laravel 在通过标准 API 路由配置加载 `routes/api.php` 时，默认会添加 `/api` 前缀。

因此，可以结合 `Route::domain()` 实现指定域名的 API 路由。

例如：

```php
use Illuminate\Support\Facades\Route;

Route::domain(config('app.api_domain'))->group(function () {

    Route::post('/register', [AuthController::class, 'register']);

    Route::get('/ping', function () {
        return response()->json([
            'status' => 'ok',
        ]);
    });

});
```

最终访问地址为：

```text
POST https://api.example.com/api/register
GET  https://api.example.com/api/ping
```

建议将 API 域名放在配置文件中管理，而不是直接写死在路由文件中。

例如，在 `config/app.php` 中添加：

```php
'api_domain' => env('API_DOMAIN'),
```

然后在 `.env` 中配置：

```dotenv
API_DOMAIN=api.example.com
```

这样可以方便地在不同环境之间切换 API 域名。

## 5. 统一 API 异常响应格式

Laravel 在遇到不存在的路由时，可能会返回包含异常类、文件路径和代码行号的详细信息。

例如：

```json
{
    "message": "The route api/register could not be found.",
    "exception": "Symfony\\Component\\HttpKernel\\Exception\\NotFoundHttpException",
    "file": "/var/www/project/vendor/laravel/framework/src/Illuminate/Routing/AbstractRouteCollection.php",
    "line": 44
}
```

这样的响应不适合直接暴露给生产环境中的 API 客户端。

更好的方式是在：

`bootstrap/app.php`

中统一处理异常响应。

### 5.1 处理 404 和 405 异常

首先引入需要使用的异常类：

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\MethodNotAllowedHttpException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
```

然后在 `withExceptions()` 中注册异常处理器：

```php
->withExceptions(function (Exceptions $exceptions): void {

    // 处理不存在的路由
    $exceptions->render(function (
        NotFoundHttpException $e,
        Request $request
    ) {
        return response()->json([
            'code' => 404,
            'message' => 'Not Found',
            'data' => null,
        ], 404);
    });

    // 处理不支持的 HTTP 请求方式
    $exceptions->render(function (
        MethodNotAllowedHttpException $e,
        Request $request
    ) {
        return response()->json([
            'code' => 405,
            'message' => 'Method Not Allowed',
            'data' => null,
        ], 405);
    });

})
```

这样可以让 API 客户端始终获得相对统一的错误响应结构。

### 5.2 控制异常是否返回 JSON

Laravel 还提供了 `shouldRenderJsonWhen()` 方法，用于决定异常应该以 JSON 还是 HTML 格式返回。

对于纯 API 项目，可以直接强制所有异常返回 JSON：

```php
$exceptions->shouldRenderJsonWhen(
    fn () => true
);
```

但如果项目同时提供 API 和 Web 页面，就不适合采用这种全局强制 JSON 的方式。

否则，普通 Web 页面发生异常时也可能返回 JSON，而不是正常的 HTML 错误页面。

因此，需要根据请求类型进行区分。

## 6. 实现 API 和 Web 路由共存

很多实际项目并不是纯 API 服务，而是同时需要提供 API 接口和传统 Web 页面。

例如：

```text
api.example.com/api/register
api.example.com/api/login

www.example.com/
www.example.com/login
www.example.com/dashboard
```

在这种架构下，不能简单地关闭所有 Web 路由，也不能强制所有异常都返回 JSON。

更合理的方式是先判断请求属于 API 还是 Web，再决定异常响应格式。

### 6.1 同时启用 Web 和 API 路由

在 `bootstrap/app.php` 中保留两套路由注册：

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',
    commands: __DIR__.'/../routes/console.php',
    // health: '/up',
)
```

这样 Laravel 就可以同时处理 Web 和 API 请求。

### 6.2 定义统一的 API 请求判断方法

在 `withExceptions()` 中定义一个可复用的闭包：

```php
$isApiRequest = static function (Request $request): bool {
    return $request->is('api/*')
        || $request->getHost() === config('app.api_domain')
        || $request->expectsJson();
};
```

这里通过三个条件判断请求是否属于 API：

1. 请求路径是否以 `/api/` 开头。
2. 当前请求域名是否与配置的 API 域名一致。
3. 客户端是否通过请求头明确要求返回 JSON。

其中，域名判断尤其有用。

例如，当用户直接访问 API 专属域名的根路径时，即使浏览器没有携带 `Accept: application/json` 请求头，也可以将其识别为 API 请求。

### 6.3 配置条件式 JSON 异常渲染

使用前面定义的闭包配置 `shouldRenderJsonWhen()`：

```php
$exceptions->shouldRenderJsonWhen(
    fn (Request $request, Throwable $e): bool =>
        $isApiRequest($request)
);
```

这样：

- API 请求发生异常时，返回 JSON。
- 普通 Web 请求发生异常时，继续使用 Laravel 默认的 HTML 异常渲染方式。

两种请求就不会互相影响。

### 6.4 自定义 404 和 405 响应

继续使用相同的请求判断方法处理具体异常：

```php
$exceptions->render(function (
    NotFoundHttpException $e,
    Request $request
) use ($isApiRequest) {

    if ($isApiRequest($request)) {
        return response()->json([
            'code' => 404,
            'message' => 'Not Found',
            'data' => null,
        ], 404);
    }

    return null;
});

$exceptions->render(function (
    MethodNotAllowedHttpException $e,
    Request $request
) use ($isApiRequest) {

    if ($isApiRequest($request)) {
        return response()->json([
            'code' => 405,
            'message' => 'Method Not Allowed',
            'data' => null,
        ], 405);
    }

    return null;
});
```

这里需要注意：

当请求属于 API 时，返回自定义 JSON 响应。

当请求属于 Web 时，返回 `null`，让 Laravel 继续使用默认异常渲染机制。

这样既可以保持 API 响应的一致性，也不会影响 Web 页面原有的错误处理方式。

## 7. bootstrap/app.php 完整配置示例

将前面的配置整合起来，对于同时支持 API 和 Web 的 Laravel 13 项目，可以参考以下完整配置：

```php
<?php

use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\MethodNotAllowedHttpException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
use Throwable;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
        // health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware): void {
        //
    })
    ->withExceptions(function (Exceptions $exceptions): void {

        // 判断当前请求是否属于 API
        $isApiRequest = static function (Request $request): bool {
            return $request->is('api/*')
                || $request->getHost() === config('app.api_domain')
                || $request->expectsJson();
        };

        // API 异常统一使用 JSON 格式
        $exceptions->shouldRenderJsonWhen(
            fn (Request $request, Throwable $e): bool =>
                $isApiRequest($request)
        );

        // 处理 404：路由不存在
        $exceptions->render(function (
            NotFoundHttpException $e,
            Request $request
        ) use ($isApiRequest) {

            if ($isApiRequest($request)) {
                return response()->json([
                    'code' => 404,
                    'message' => 'Not Found',
                    'data' => null,
                ], 404);
            }

            return null;
        });

        // 处理 405：请求方式不允许
        $exceptions->render(function (
            MethodNotAllowedHttpException $e,
            Request $request
        ) use ($isApiRequest) {

            if ($isApiRequest($request)) {
                return response()->json([
                    'code' => 405,
                    'message' => 'Method Not Allowed',
                    'data' => null,
                ], 405);
            }

            return null;
        });

    })
    ->create();
```

同时需要确保 `app.api_domain` 已经在 `config/app.php` 中正确配置。

## 8. 生产环境部署注意事项

自定义异常处理可以改善 API 响应的一致性，但它不能代替生产环境的安全配置。

### 8.1 生产环境关闭调试模式

生产环境应该始终使用：

```dotenv
APP_ENV=production
APP_DEBUG=false
```

即使已经接管了 404 和 405 异常，其他没有单独处理的异常仍然可能暴露调试信息。

例如：

- 数据库连接失败。
- 应用程序内部错误。
- 依赖组件加载失败。
- 未预期的运行时异常。

关闭调试模式可以避免将详细异常信息暴露给外部客户端。

### 8.2 刷新配置缓存和路由缓存

修改环境变量或配置文件后，需要刷新相关缓存：

```bash
php artisan optimize:clear
php artisan config:cache
```

如果修改了路由定义，在需要使用路由缓存的生产环境中，还应重新生成路由缓存：

```bash
php artisan route:cache
```

可以通过以下命令检查当前注册的路由：

```bash
php artisan route:list
```

尤其是在使用域名路由时，这个命令非常有用，可以检查实际注册的 Domain 和 URI 是否符合预期。

### 8.3 检查域名和 HTTP 请求方式

如果已经定义的 API 接口仍然返回 404，建议检查以下几个方面：

- 请求使用的域名是否正确。
- Nginx 是否正确传递原始 Host 请求头。
- 客户端使用的 HTTP 请求方式是否正确。
- 路由缓存是否已经更新。
- 最终注册的路由是否包含预期的 `/api` 前缀。

例如，注册接口如果定义为 POST 请求，就应该使用 POST 方式进行测试，而不是直接在浏览器地址栏中打开。

## 总结

升级和维护 Laravel 应用，不仅仅是更新框架版本，还需要同步整理旧版配置和应用架构。

一个比较规范的 Laravel 13 项目，应该重点关注日志、路由和异常处理三个方面。

本文的核心内容可以总结为：

1. 使用 `LOG_CHANNEL` 和 `LOG_LEVEL` 替代旧版日志环境变量。
2. 使用 Laravel 内置的 `daily` 通道实现日志按天轮转。
3. 通过 Monolog 自定义日志文件名称，满足不同的归档需求。
4. 根据项目实际需求移除默认的 Laravel 欢迎页面。
5. 保持 API 和 Web 两套路由独立，同时支持共存。
6. 使用 `shouldRenderJsonWhen()` 区分 API 和 Web 异常响应。
7. 自定义 404 和 405 响应，避免向客户端暴露不必要的调试信息。
8. 生产环境始终关闭 `APP_DEBUG`。

通过这些配置，可以让 Laravel 13 项目拥有更加规范的日志管理机制、更清晰的路由结构，以及统一且安全的 API 异常响应。