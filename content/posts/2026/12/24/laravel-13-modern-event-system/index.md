+++
title = "Building a Modern Event System in Laravel 13"
slug = "laravel-13-modern-event-system"
date = 2026-12-24T10:00:00+08:00
lastmod = 2026-12-24T10:00:00+08:00
description = "Learn how to build a modern event system in Laravel 13, including event dispatching, listener auto-discovery, handling multiple events with one listener, and migrating legacy event configurations."
tags = ["Laravel", "Laravel 13", "PHP", "Events", "Listeners"]
categories = ["Laravel", "Development"]
keywords = ["Laravel 13 Events", "Laravel Event Listener", "Event Auto Discovery", "Laravel Event Dispatching", "PHP Union Types"]
draft = false

toc = true

image = "cover.png"
image_alt = "Laravel 13 Modern Event System – Event Dispatching, Listener Auto-Discovery and Multiple Event Listeners"

+++

# Building a Modern Event System in Laravel 13

Laravel provides a powerful event system that allows different parts of an application to communicate without being tightly coupled.

When starting a new Laravel 13 project, you do not need to carry over every configuration pattern from older Laravel applications. The modern event system supports automatic listener discovery, cleaner event classes, and flexible event dispatching.

This article explains how to build an event-driven architecture in Laravel 13, migrate ideas from legacy projects, and handle multiple events with a single listener.

## 1. Understanding Event Dispatching in Laravel 13

In older Laravel applications, you may frequently encounter code like this:

```php
$resp = event(new DemoRecordEvent(
    $record,
    $platform,
    $version,
    $appName
));
```

The `event()` helper is still supported in Laravel 13. There is no need to replace it simply because you are upgrading Laravel.

However, Laravel also provides a more modern static dispatching syntax through the `Dispatchable` trait.

For example:

```php
DemoRecordEvent::dispatch(
    $record,
    $platform,
    $version,
    $appName
);
```

Both approaches dispatch the event.

### When should you use each approach?

**When you need listener return values:**

```php
$resp = event(new DemoRecordEvent(
    $record,
    $platform,
    $version,
    $appName
));
```

The event dispatcher can collect non-null return values from synchronous listeners into an array when dispatching without halting execution.

**When you only need to trigger an event:**

```php
DemoRecordEvent::dispatch(
    $record,
    $platform,
    $version,
    $appName
);
```

There is no reason to assign the result to a variable if the application never uses it.

You can also dispatch events conditionally:

```php
DemoRecordEvent::dispatchIf(
    $condition,
    $record,
    $platform,
    $version,
    $appName
);
```

For new Laravel 13 projects, the static dispatching syntax is a clean and readable choice.

## 2. Creating Modern Event Classes

Older Laravel projects often use an event base class:

```php
class Record extends Event
{
    use SerializesModels;

    public $record;
    public $tag = 'record';
    public $user_id;
    public $appVersion;
    public $platform;
    public $appName;

    public function __construct(
        $record,
        $platform = '',
        $appVersion = '',
        $appName = ''
    ) {
        $this->record = $record;
        $this->user_id = $record['user_id'];
        $this->appVersion = $appVersion;
        $this->platform = $platform;
        $this->appName = $appName;
    }

    public function broadcastOn()
    {
        return [];
    }
}
```

This pattern comes from older Laravel conventions.

In modern Laravel applications, an event can simply be a PHP class. You do not need an empty base event class or a `broadcastOn()` method unless you actually implement broadcasting.

### Recommended Laravel 13 implementation

Create an event:

```bash
php artisan make:event Demo/Record
```

Then implement it using constructor property promotion:

```php
<?php

namespace App\Events\Demo;

use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class Record
{
    use Dispatchable, SerializesModels;

    public string $tag = 'record';

    public mixed $user_id;

    public function __construct(
        public mixed $record,
        public string $platform = '',
        public string $appVersion = '',
        public string $appName = '',
    ) {
        $this->user_id = is_array($record)
            ? ($record['user_id'] ?? null)
            : ($record->user_id ?? null);
    }
}
```

Several improvements are worth noting:

- `Dispatchable` enables static event dispatching through `Record::dispatch()`.
- `SerializesModels` supports model serialization when events are queued.
- Constructor property promotion eliminates repetitive property declarations and assignments.
- `mixed` allows the event to accept different data structures.
- The null coalescing operator prevents errors when the expected `user_id` value is missing.

The event can now be dispatched like this:

```php
Record::dispatch(
    $record,
    $platform,
    $appVersion,
    $appName
);
```

## 3. Where Does the Actual Event Logic Live?

An event represents something that has happened. The actual business logic should normally live in a listener.

For example, after a record is created, you may want to:

- Send a notification.
- Update user activity statistics.
- Correct content categories.
- Generate an automated reply.
- Update related database records.

Each operation can be implemented in a separate listener.

Create a listener:

```bash
php artisan make:listener Demo/RobotReply --event=Demo/Record
```

The generated listener can look like this:

```php
<?php

namespace App\Listeners\Demo;

use App\Events\Demo\Record;

class RobotReply
{
    public function handle(Record $event): void
    {
        $record = $event->record;
        $userId = $event->user_id;
        $platform = $event->platform;
        $appVersion = $event->appVersion;
        $appName = $event->appName;

        // Implement business logic here.
    }
}
```

The `handle()` method receives the event instance and can access all its public properties.

### Laravel 13 Listener Auto-Discovery

Laravel 13 supports automatic event listener discovery.

In a standard project configuration, listeners inside `app/Listeners` can be discovered based on their event type hints.

For example:

```php
public function handle(Record $event): void
{
    // Handle the event.
}
```

When Laravel discovers this listener, it can automatically associate it with the `Record` event.

For standard listeners, you do not need to manually maintain an event-to-listener mapping array.

You can verify the registered listeners using:

```bash
php artisan event:list
```

## 4. Handling Multiple Events with One Listener

A common requirement in larger applications is to let one listener handle multiple event types.

Consider an existing application where `UserActiveRecord` handles seven different events:

- Record
- InteractionReply
- UserCollectInfo
- UserLike
- UserMemoryWords
- UserRequestImage
- UserGuide

All these events need to update user activity statistics.

There are two possible approaches.

### Approach A: Use PHP Union Types

PHP 8 supports union types, allowing a method parameter to accept multiple class types.

For example:

```php
<?php

namespace App\Listeners\Demo;

use App\Events\Demo\Record;
use App\Events\Demo\InteractionReply;
use App\Events\Demo\UserCollectInfo;
use App\Events\Demo\UserLike;
use App\Events\Demo\UserMemoryWords;
use App\Events\Demo\UserRequestImage;
use App\Events\Demo\UserGuide;

class UserActiveRecord
{
    public function handle(
        Record
        | InteractionReply
        | UserCollectInfo
        | UserLike
        | UserMemoryWords
        | UserRequestImage
        | UserGuide $event
    ): void {
        $userId = $event->user_id;

        // Update user activity statistics.
    }
}
```

This keeps the shared business logic in one place instead of creating seven separate listeners.

However, do not assume that every Laravel listener discovery mechanism automatically registers every member of a union type. Verify the actual registrations with `event:list`. If necessary, explicitly register each event.

### Creating the Listener

You only need to execute the Artisan command once:

```bash
php artisan make:listener Reply/UserActiveRecord --event=Sync/Record1
```

After generating the listener, manually add the other event classes to the method signature.

Do not execute the same command repeatedly for different events:

```bash
php artisan make:listener Reply/UserActiveRecord --event=Sync/Record1

php artisan make:listener Reply/UserActiveRecord --event=Sync/Record2

php artisan make:listener Reply/UserActiveRecord --event=Sync/Record3
```

The problem is that `make:listener` creates a new file. It does not incrementally modify an existing listener.

The second execution will encounter an existing file rather than adding another event association.

### Approach B: Use a Shared Interface

When multiple events share the same business characteristics, an interface can provide a cleaner architecture.

For example, define an interface:

```php
<?php

namespace App\Contracts;

interface TracksUserActivity
{
    public function getUserId(): int|string|null;
}
```

Each relevant event implements this interface:

```php
class Record implements TracksUserActivity
{
    use Dispatchable, SerializesModels;

    public function __construct(
        public mixed $record
    ) {}

    public function getUserId(): int|string|null
    {
        return $this->record['user_id'] ?? null;
    }
}
```

The other six events can implement the same contract.

The listener then depends on the interface rather than individual event classes:

```php
<?php

namespace App\Listeners\Reply;

use App\Contracts\TracksUserActivity;

class UserActiveRecord
{
    public function handle(TracksUserActivity $event): void
    {
        $userId = $event->getUserId();

        // Update user activity statistics.
    }
}
```

Because automatic event discovery is based on concrete event type hints, register the interface explicitly:

```php
use App\Contracts\TracksUserActivity;
use App\Listeners\Reply\UserActiveRecord;
use Illuminate\Support\Facades\Event;

Event::listen(
    TracksUserActivity::class,
    UserActiveRecord::class
);
```

The interface approach is particularly useful when the application is expected to add more event types in the future.

Instead of modifying the listener every time a new event is introduced, simply implement the shared interface.

## 5. Multiple Listeners for One Event

Laravel also supports associating multiple listeners with a single event.

For example, a `Record` event might need four different operations:

```text
Record
 ├── RobotReply
 ├── FixErrorCategory
 ├── UpdateUserStarMood
 └── UserActiveRecord
```

Each listener handles an independent responsibility.

This structure helps keep business logic modular and easier to maintain.

If the listeners do not depend on a specific execution order, automatic discovery can be convenient.

However, if the business logic requires a strict execution sequence, explicitly register the listeners in the desired order rather than relying on automatic discovery.

## 6. Migrating Legacy EventServiceProvider Configurations

Older Laravel applications commonly maintain event mappings in `EventServiceProvider.php`.

For example:

```php
protected $listen = [
    'App\Events\Demo\Record' => [
        'App\Listeners\Demo\RobotReply',
        'App\Listeners\Demo\FixErrorCategory',
        'App\Listeners\Demo\UpdateUserStarMood',
        'App\Listeners\Demo\UserActiveRecord',
    ],
];
```

In a new Laravel 13 project, you generally do not need to recreate this entire provider just to register ordinary listeners.

If you prefer explicit event registration, you can register listeners in `AppServiceProvider`.

For example:

```php
<?php

namespace App\Providers;

use App\Events\Demo\Record;
use App\Listeners\Demo\RobotReply;
use App\Listeners\Demo\FixErrorCategory;
use App\Listeners\Demo\UpdateUserStarMood;
use App\Listeners\Demo\UserActiveRecord;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        Event::listen(Record::class, [
            RobotReply::class,
            FixErrorCategory::class,
            UpdateUserStarMood::class,
            UserActiveRecord::class,
        ]);
    }
}
```

This approach is useful when:

- You want to preserve an explicit event-to-listener mapping.
- Listener execution order matters.
- You need to register interface-based listeners.
- You prefer centralized event configuration.

**Important:** Avoid registering the same listener through both automatic discovery and manual registration. Otherwise, the same business logic may execute more than once.

For projects that rely entirely on explicit registration, automatic discovery can be disabled in `bootstrap/app.php`:

```php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        // Routing configuration...
    )
    ->withEvents(discover: [])
    ->withMiddleware(function (Middleware $middleware) {
        // Middleware configuration...
    })
    ->create();
```

Use this only when you intentionally want to manage all application event listeners manually.

## 7. Other Legacy EventServiceProvider Responsibilities

An important detail when migrating old applications is that `EventServiceProvider` may contain logic unrelated to application events.

For example, an older provider might contain LaravelS callbacks:

```php
$events->listen('laravels.received_request', function ($req, $app) {
    // Request-specific logic.
});
```

It might also dynamically register authentication providers based on the request hostname:

```php
if ($_SERVER['HTTP_HOST'] === config('routes.CRM_HOST')) {
    $app->register(
        'App\Providers\CrmAuthServiceProvider',
        [],
        true
    );
}
```

These responsibilities should not automatically be moved into the new event configuration.

### HTTPS and Reverse Proxy Configuration

For modern Laravel applications running behind a reverse proxy, use trusted proxy configuration instead of manually checking server variables.

For example:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->trustProxies(at: '*');
})
```

In production, configure trusted proxy addresses appropriately rather than blindly trusting every proxy.

### Multi-Domain Authentication

If an application has multiple domains, such as:

- Admin application
- CRM application
- Article management application

A cleaner architecture is to separate routing and authentication responsibilities.

You can define different route files and apply the corresponding authentication guards or middleware.

For example:

```php
Route::middleware('auth:admin')
    ->group(function () {
        // Admin routes.
    });

Route::middleware('auth:crm')
    ->group(function () {
        // CRM routes.
    });
```

This keeps authentication logic separate from event registration.

If the application still uses LaravelS, its lifecycle callbacks should be retained and migrated according to the LaravelS integration requirements. If the application has moved to PHP-FPM or Octane, review those callbacks separately.

## 8. Understanding the Output of php artisan event:list

After configuring your listeners, execute:

```bash
php artisan event:list
```

You may see framework events such as:

```text
Illuminate\Auth\Events\Registered
  ⇂ Illuminate\Auth\Listeners\SendEmailVerificationNotification

Illuminate\Console\Events\CommandFinished
  ⇂ Closure at: FoundationServiceProvider.php

Illuminate\Database\Events\QueryExecuted
  ⇂ Closure at: Exceptions/Renderer/Listener.php

Illuminate\Queue\Events\JobProcessing
  ⇂ Closure at: ContextServiceProvider.php
```

These are generally registered by Laravel itself or its installed packages.

They support framework functionality such as:

- Email verification notifications.
- Console command lifecycle handling.
- Database query monitoring.
- Exception reporting and debugging.
- Queue job lifecycle management.
- Logging context management.
- Application locale synchronization.

You normally do not need to remove or modify these framework listeners.

They are independent of your application-specific events.

### Filtering Your Application Events

If you only want to inspect your own event registrations, use:

```bash
php artisan event:list --event=App\\Events
```

This makes it easier to verify whether your application events are associated with the expected listeners.

For example, you should be able to confirm that `Sync\Record1`, `Sync\Record2`, and `Sync\Record3` are all associated with `Reply\UserActiveRecord`.

## 9. Recommended Development Workflow

When building an event-driven system in a new Laravel 13 application, the following workflow is a practical starting point.

**Step 1: Create an event**

```bash
php artisan make:event Sync/Record
```

**Step 2: Add the Dispatchable trait**

```php
use Illuminate\Foundation\Events\Dispatchable;

class Record
{
    use Dispatchable;
}
```

**Step 3: Create a listener**

```bash
php artisan make:listener Reply/UserActiveRecord --event=Sync/Record
```

**Step 4: Implement the business logic**

Write the actual processing logic inside the listener's `handle()` method.

**Step 5: Register additional event types**

If one listener needs to handle multiple events, use a union type or a shared interface with explicit registration.

**Step 6: Verify event registration**

```bash
php artisan event:list
```

**Step 7: Check production event caching**

If event caching is enabled, rebuild the event cache after changing event registrations:

```bash
php artisan event:cache
```

This ensures the cached event mapping reflects the latest configuration.

## Conclusion

Laravel 13 provides a cleaner foundation for building event-driven applications.

When starting a new project, there is no need to reproduce every legacy pattern from older Laravel versions.

The key practices are:

1. Use `Dispatchable` and constructor property promotion to simplify event classes.
2. Use `Event::dispatch()` or the static `EventClass::dispatch()` syntax for event dispatching.
3. Keep business logic inside dedicated listeners.
4. Use automatic listener discovery for straightforward event relationships.
5. Use union types or shared interfaces when multiple events need to share business logic, verifying actual listener registration.
6. Use explicit registration when execution order or interface-based dispatching requires it.
7. Keep framework event listeners intact.
8. Separate HTTP lifecycle, authentication, and reverse proxy configuration from event responsibilities.

Most importantly, when migrating an old application or designing a new one, focus on the responsibilities of each component rather than simply copying the previous project's configuration.

A well-organized event system makes an application easier to extend, test, and maintain as its business requirements grow.