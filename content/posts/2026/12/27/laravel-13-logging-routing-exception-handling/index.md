+++
title = "Laravel 13: Modern Logging, Routing, and Exception Handling"
slug = "laravel-13-logging-routing-exception-handling"
date = 2026-12-27T17:30:00+08:00
lastmod = 2026-12-27T17:30:00+08:00
draft = false
description = "A practical guide to modernizing Laravel 13 logging, removing default welcome pages, configuring API and Web routes, and standardizing exception responses."
tags = ["Laravel", "Laravel 13", "PHP", "API", "Logging", "Exception Handling"]
categories = ["Development"]

toc = true

image = "cover.png"
image_alt = "Laravel 13 tutorial cover illustrating modern logging, API and web routing, and custom JSON exception handling on a laptop"

+++

# Laravel 13: Modern Logging, Routing, and Exception Handling

When upgrading an older Laravel application or starting a new Laravel 13 project, several default configurations are worth reviewing.

Legacy environment variables, default welcome pages, routing behavior, and exception responses may not fit the architecture of a modern application.

In this article, we will cover four important areas:

- Configuring daily log files using Laravel's modern logging system.
- Replacing outdated environment variables.
- Removing the default Laravel welcome page.
- Configuring API and Web routes with consistent exception handling.

## 1. Configure Daily Log Files in Laravel 13

Laravel provides a built-in `daily` logging channel that automatically creates a separate log file for each day.

By default, generated files follow this naming convention:

```text
storage/logs/laravel-2026-12-28.log
storage/logs/laravel-2026-12-29.log
storage/logs/laravel-2026-12-30.log
```

### 1.1 Configure Environment Variables

Update your `.env` file:

```dotenv
LOG_CHANNEL=daily
LOG_LEVEL=debug
LOG_DAILY_DAYS=14
```

The settings control:

- `LOG_CHANNEL`: The default logging channel.
- `LOG_LEVEL`: The minimum logging level.
- `LOG_DAILY_DAYS`: The number of days to retain log files.

### 1.2 Configure config/logging.php

Make sure the daily channel is configured correctly:

```php
'daily' => [
    'driver' => 'daily',
    'path' => storage_path('logs/laravel.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'days' => env('LOG_DAILY_DAYS', 14),
    'replace_placeholders' => true,
],
```

You can also use a stack channel to combine multiple logging channels:

```php
'stack' => [
    'driver' => 'stack',
    'channels' => explode(',', env('LOG_STACK', 'daily')),
    'ignore_exceptions' => false,
],
```

Then configure:

```dotenv
LOG_CHANNEL=stack
LOG_STACK=daily
```

### 1.3 Customize Daily Log File Names

If the default `laravel-YYYY-MM-DD.log` naming convention does not meet your requirements, you can customize the filename format through Monolog's `RotatingFileHandler`.

For example, you may want:

```text
storage/logs/2026-12-28.log
```

First, create a custom logging class:

`app/Logging/CustomizeDailyFilename.php`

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

Then register the class using the `tap` option:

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

You can also use different filename formats:

```php
// 20261228.log
$handler->setFilenameFormat('{date}', 'Ymd');

// laravel-20261228.log
$handler->setFilenameFormat('{filename}-{date}', 'Ymd');

// Monthly directory structure
$handler->setFilenameFormat('{date}/{filename}', 'Y-m');
```

### 1.4 File Permissions in Multi-Process Environments

One important issue in production environments is file ownership.

For example, your application may have multiple processes:

- PHP-FPM running as `www-data`.
- Queue workers running under another user.
- Scheduled tasks running under a different account.

If one process creates the daily log file first, other processes may encounter permission errors.

To avoid this problem:

1. Prefer running application processes under a consistent user.
2. Make sure the log directory has appropriate group permissions.
3. Configure the file permission option when necessary:

```php
'permission' => 0664,
```

Remember that file permissions alone do not solve every ownership problem. Directory ownership and group membership must also be configured correctly.

## 2. Migrate Legacy Logging Environment Variables

Older Laravel applications may still contain environment variables such as:

```dotenv
APP_ENV=local
APP_DEBUG=true
APP_LOG=daily
APP_LOG_LEVEL=debug
LOG_SQL_QUERY=true
```

These settings should be reviewed when migrating to Laravel 13.

### 2.1 Modern Environment Variable Mapping

| Legacy Variable | Laravel 13 Configuration | Action |
|---|---|---|
| `APP_ENV` | `APP_ENV` | Keep |
| `APP_DEBUG` | `APP_DEBUG` | Keep |
| `APP_LOG` | `LOG_CHANNEL` | Replace |
| `APP_LOG_LEVEL` | `LOG_LEVEL` | Replace |
| `LOG_SQL_QUERY` | Custom configuration | Remove or migrate |
| Not configured | `LOG_DAILY_DAYS` | Add if needed |

The modern configuration should look like this:

```dotenv
APP_ENV=local
APP_DEBUG=true

LOG_CHANNEL=daily
LOG_LEVEL=debug
LOG_DAILY_DAYS=14
```

The old `APP_LOG` and `APP_LOG_LEVEL` variables are not the standard logging configuration used by modern Laravel applications.

### 2.2 What About LOG_SQL_QUERY?

`LOG_SQL_QUERY` is not a built-in Laravel environment variable.

It is typically a custom switch implemented in older projects to control SQL logging.

If you no longer need this functionality, you can remove it.

If you still need SQL logging, Laravel provides `DB::listen()`.

For example, add a custom configuration option to `config/database.php`:

```php
'log_sql_query' => env('LOG_SQL_QUERY', false),
```

Then register the listener in `AppServiceProvider`:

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

This approach keeps environment variable access inside configuration files rather than scattering `env()` calls throughout application code.

Be careful when enabling SQL logging in production, as query bindings may contain sensitive information and logging every query can generate substantial disk usage.

## 3. Remove the Default Laravel Welcome Page

A new Laravel application includes a default welcome page.

If your application is primarily an API backend, this page may be unnecessary.

The default route is usually defined in:

`routes/web.php`

```php
Route::get('/', function () {
    return view('welcome');
});
```

You can remove or replace this route depending on your application architecture.

### 3.1 Remove the Default Welcome Route

If you do not need a public homepage, remove the default route.

You can also delete:

```text
resources/views/welcome.blade.php
```

Make sure no other route references this view before deleting it.

### 3.2 Return JSON for the Root Path

If you want the root URL to return a simple API status:

```php
Route::get('/', function () {
    return response()->json([
        'status' => 'ok',
    ]);
});
```

Alternatively, return a 404 response:

```php
Route::get('/', function () {
    abort(404);
});
```

### 3.3 Remove Unnecessary Web Routing

For an application that only provides API endpoints, you can remove the Web route registration from `bootstrap/app.php`.

```php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
    )
    ->create();
```

You can also remove the default health endpoint if you do not need it:

```php
health: '/up',
```

The health endpoint is useful for infrastructure monitoring, so keep it if your deployment environment depends on it.

## 4. Configure API Domain Routing

Laravel automatically applies the `/api` prefix when loading `routes/api.php` through the standard API routing configuration.

You can combine this with domain-based routing.

For example:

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

The resulting endpoints are:

```text
POST https://api.example.com/api/register
GET  https://api.example.com/api/ping
```

The actual domain should be configured in your application configuration rather than hardcoded in route definitions.

For example, add the following to `config/app.php`:

```php
'api_domain' => env('API_DOMAIN'),
```

Then configure:

```dotenv
API_DOMAIN=api.example.com
```

This makes domain configuration easier to maintain across different environments.

## 5. Standardize API Exception Responses

One common issue in Laravel applications is that invalid routes may return detailed exception information.

For example:

```json
{
    "message": "The route api/register could not be found.",
    "exception": "Symfony\\Component\\HttpKernel\\Exception\\NotFoundHttpException",
    "file": "/var/www/project/vendor/laravel/framework/src/Illuminate/Routing/AbstractRouteCollection.php",
    "line": 44
}
```

This response is not suitable for a production API.

A cleaner approach is to customize exception rendering in:

`bootstrap/app.php`

### 5.1 Handle 404 and 405 Exceptions

Import the required classes:

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\MethodNotAllowedHttpException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
```

Then configure the exception handlers:

```php
->withExceptions(function (Exceptions $exceptions): void {

    // Handle routes that do not exist.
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

    // Handle unsupported HTTP methods.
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

This gives API clients a predictable response structure.

### 5.2 Control JSON Exception Rendering

Laravel also provides `shouldRenderJsonWhen()`.

For API-only applications, you can force all exception responses to use JSON:

```php
$exceptions->shouldRenderJsonWhen(
    fn () => true
);
```

However, this is not appropriate when your application provides both API and Web routes.

For mixed applications, you should distinguish API requests from normal browser requests.

## 6. Support API and Web Routes Simultaneously

Many applications need to provide both API endpoints and traditional Web pages.

For example:

```text
api.example.com/api/register
api.example.com/api/login

www.example.com/
www.example.com/login
www.example.com/dashboard
```

In this architecture, disabling all Web routing or forcing every exception into JSON would break normal Web behavior.

The better approach is to classify requests before rendering exceptions.

### 6.1 Keep Both Routing Files Enabled

Configure `bootstrap/app.php`:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',
    commands: __DIR__.'/../routes/console.php',
    // health: '/up',
)
```

This allows Laravel to handle both Web and API requests.

### 6.2 Define a Shared API Request Detection Function

Inside `withExceptions()`, define a reusable closure:

```php
$isApiRequest = static function (Request $request): bool {
    return $request->is('api/*')
        || $request->getHost() === config('app.api_domain')
        || $request->expectsJson();
};
```

This identifies API requests based on three conditions:

1. The request URI starts with `/api/`.
2. The request host matches the configured API domain.
3. The client explicitly expects a JSON response.

The domain condition is particularly useful when an API domain should return JSON errors even when someone visits its root URL directly from a browser.

### 6.3 Configure Conditional JSON Rendering

Use the shared closure with Laravel's exception configuration:

```php
$exceptions->shouldRenderJsonWhen(
    fn (Request $request, Throwable $e): bool =>
        $isApiRequest($request)
);
```

Now API requests receive JSON responses, while ordinary Web requests can continue rendering HTML error pages.

### 6.4 Customize 404 and 405 Responses

Use the same detection function for specific exceptions:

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

Returning `null` allows Laravel to continue with its default exception rendering for Web requests.

This preserves the normal HTML error pages without affecting API response consistency.

## 7. Complete bootstrap/app.php Configuration

Combining the previous configurations, the following is a practical example for an application that supports both API and Web routes.

```php
<?php

use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\MethodNotAllowedHttpException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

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

        // Determine whether the current request belongs to the API.
        $isApiRequest = static function (Request $request): bool {
            return $request->is('api/*')
                || $request->getHost() === config('app.api_domain')
                || $request->expectsJson();
        };

        // Render API exceptions as JSON.
        $exceptions->shouldRenderJsonWhen(
            fn (Request $request, Throwable $e): bool =>
                $isApiRequest($request)
        );

        // Handle 404 Not Found.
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

        // Handle 405 Method Not Allowed.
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

Make sure to import `Throwable`:

```php
use Throwable;
```

Also ensure that `app.api_domain` is configured correctly.

## 8. Production Security Considerations

Custom exception rendering improves response consistency, but it does not replace production security configuration.

### 8.1 Disable Debug Mode in Production

Always configure:

```dotenv
APP_ENV=production
APP_DEBUG=false
```

When debug mode is enabled, other unhandled exceptions may still expose sensitive debugging information.

Examples include:

- Database connection failures.
- Internal application errors.
- Missing dependencies.
- Unexpected runtime exceptions.

Disabling debug mode prevents detailed exception information from being exposed to external clients.

### 8.2 Refresh Configuration and Route Caches

After changing environment variables or configuration files, refresh the relevant caches:

```bash
php artisan optimize:clear
php artisan config:cache
```

If you have modified route definitions, rebuild the route cache when needed:

```bash
php artisan route:cache
```

You can inspect registered routes with:

```bash
php artisan route:list
```

This is particularly useful when debugging domain-based routing.

### 8.3 Verify Host and HTTP Method Matching

If an existing endpoint unexpectedly returns 404, check the following:

- Does the request use the correct domain?
- Is the Nginx configuration forwarding the original Host header?
- Does the request use the correct HTTP method?
- Is the route cache up to date?
- Does the registered route contain the expected `/api` prefix?

For example, a POST registration endpoint should be tested using POST rather than opening the URL directly in a browser.

## Conclusion

Modernizing a Laravel application involves more than simply updating the framework version.

A clean Laravel 13 configuration should address logging, routing, and exception handling together.

The key takeaways are:

1. Use `LOG_CHANNEL` and `LOG_LEVEL` instead of legacy logging environment variables.
2. Use Laravel's built-in `daily` channel for automatic daily log rotation.
3. Customize log filenames through Monolog when the default naming convention is insufficient.
4. Remove the default welcome page if it is not part of your application.
5. Keep API and Web routing independent while allowing them to coexist.
6. Use `shouldRenderJsonWhen()` to distinguish API exceptions from Web exceptions.
7. Customize 404 and 405 responses to prevent unnecessary debugging information from being returned.
8. Always disable `APP_DEBUG` in production.

With these configurations, a Laravel 13 application can maintain clean API responses, preserve normal Web behavior, and provide a more consistent production environment.