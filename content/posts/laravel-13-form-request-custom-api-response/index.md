+++
title = "Laravel 13 Form Request: Handling Validation Errors with a Custom API Response"
slug = "laravel-13-form-request-custom-api-response"
date = 2026-12-06T09:00:00+08:00
lastmod = 2026-12-06T09:00:00+08:00
draft = false
description = "Learn how to use Laravel 13 Form Requests to validate API input, automatically stop invalid requests, and reuse a custom API response trait for consistent error handling."
tags = ["Laravel", "PHP", "Form Request", "API Validation"]
categories = ["Development"]

toc = true

image = "cover.png"
image_alt = "Laravel 13 Form Request validation and custom API error response workflow"
+++

# Laravel 13 Form Request: Handling Validation Errors with a Custom API Response

When developing APIs with Laravel 13, input validation is an essential part of handling incoming requests.

Consider a registration or login endpoint that requires several parameters:

```php
$password = trim($request->input('password', ''));
$address = $request->input('address', '');
$vcode = $request->input('vcode', '');
$mpCode = $request->input('mp_code', 86);
$version = $request->server('app_client_version');

if (empty($address) || empty($password) || empty($vcode)) {
    return $this->apiError('params is empty', "500");
}
```

Although this approach works, placing validation logic directly inside controllers can make them harder to maintain, especially when multiple endpoints share similar validation requirements.

Laravel provides **Form Requests** to separate validation logic from controller methods.

This article explains how Form Requests work, how validation failures are handled automatically, and how to reuse a custom `ApiResponse` Trait to maintain a consistent API response format.

## 1. Create a Form Request

First, generate a Form Request using Artisan:

```bash
php artisan make:request Auth/RegisterRequest
```

Laravel creates the following file:

```text
app/Http/Requests/Auth/RegisterRequest.php
```

A Form Request class extends Laravel's `FormRequest` class and provides methods for authorization, input preparation, and validation rules.

## 2. Define Validation Rules

Here is a basic implementation:

```php
<?php

namespace App\Http\Requests\Auth;

use Illuminate\Foundation\Http\FormRequest;

class RegisterRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    protected function prepareForValidation(): void
    {
        $this->merge([
            'password' => trim((string) $this->input('password', '')),
            'mp_code'  => $this->input('mp_code', 86),
        ]);
    }

    public function rules(): array
    {
        return [
            'address'  => ['required', 'string'],
            'password' => ['required', 'string'],
            'vcode'    => ['required', 'string'],
            'mp_code'  => ['nullable', 'integer'],
        ];
    }

    public function messages(): array
    {
        return [
            'address.required'  => 'params is empty',
            'password.required' => 'params is empty',
            'vcode.required'    => 'params is empty',
        ];
    }
}
```

There are three important methods:

- `authorize()`: Determines whether the request is authorized. For a typical public API endpoint, returning `true` is sufficient.
- `prepareForValidation()`: Modifies input data before validation. Here, it trims the password and supplies a default country code.
- `rules()`: Defines the validation requirements for each input parameter.

The `messages()` method allows you to customize validation error messages.

## 3. Customize Validation Error Responses

By default, Laravel handles Form Request validation failures automatically.

However, API projects often have an existing response format, such as:

```json
{
    "code": "500",
    "message": "params is empty",
    "data": null
}
```

Suppose your project already has an `ApiResponse` Trait containing a reusable `apiError()` method:

```php
<?php

namespace App\Traits;

trait ApiResponse
{
    public function apiError(
        string $message,
        string $code = "500",
        $data = null
    ) {
        return response()->json([
            'code'    => $code,
            'message' => $message,
            'data'    => $data,
        ], 200);
    }
}
```

You can reuse this Trait directly inside your Form Request.

### Use ApiResponse in RegisterRequest

Import the Trait and override `failedValidation()`:

```php
<?php

namespace App\Http\Requests\Auth;

use App\Traits\ApiResponse;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Contracts\Validation\Validator;
use Illuminate\Http\Exceptions\HttpResponseException;

class RegisterRequest extends FormRequest
{
    use ApiResponse;

    public function authorize(): bool
    {
        return true;
    }

    protected function prepareForValidation(): void
    {
        $this->merge([
            'password' => trim((string) $this->input('password', '')),
            'mp_code'  => $this->input('mp_code', 86),
        ]);
    }

    public function rules(): array
    {
        return [
            'address'  => ['required', 'string'],
            'password' => ['required', 'string'],
            'vcode'    => ['required', 'string'],
            'mp_code'  => ['nullable', 'integer'],
        ];
    }

    public function messages(): array
    {
        return [
            'address.required'  => 'params is empty',
            'password.required' => 'params is empty',
            'vcode.required'    => 'params is empty',
        ];
    }

    protected function failedValidation(Validator $validator): void
    {
        throw new HttpResponseException(
            $this->apiError(
                $validator->errors()->first(),
                "500"
            )
        );
    }
}
```

The important part is:

```php
protected function failedValidation(Validator $validator): void
{
    throw new HttpResponseException(
        $this->apiError(
            $validator->errors()->first(),
            "500"
        )
    );
}
```

**Why use `HttpResponseException`?**

The `failedValidation()` method is not designed to return a response directly. Throwing an `HttpResponseException` tells Laravel to stop the current request and return the supplied response immediately.

This allows your Form Request to reuse the same `apiError()` method as your controllers.

## 4. Use RegisterRequest in the Controller

Once validation is configured, inject `RegisterRequest` into your controller method:

```php
use App\Http\Requests\Auth\RegisterRequest;

public function register(RegisterRequest $request)
{
    // All validation rules have already passed.

    $validated = $request->validated();

    $password = $validated['password'];
    $address  = $validated['address'];
    $vcode    = $validated['vcode'];
    $mpCode   = $validated['mp_code'] ?? 86;

    $version = $request->server('app_client_version')
        ?? $request->header('app-client-version');

    // Continue with registration logic...
}
```

Notice that there is no additional validation check inside the controller.

You can directly retrieve validated input using:

```php
$validated = $request->validated();
```

The `validated()` method returns the data that has passed the validation rules.

## 5. Does Form Request Automatically Stop Invalid Requests?

Yes. This is one of the most useful features of Laravel Form Requests.

Validation happens **before the controller method is executed**.

The request lifecycle can be simplified as follows:

1. Laravel resolves the controller method dependencies.
2. Laravel detects that the method requires a Form Request.
3. The Form Request executes its authorization and validation logic.
4. Laravel checks whether validation succeeds.

There are two possible outcomes.

**Validation succeeds:**

- Laravel allows the request to continue.
- The controller method executes.
- You can retrieve validated data using `$request->validated()`.
- The remaining business logic continues normally.

**Validation fails:**

- Laravel calls `failedValidation()`.
- The custom `HttpResponseException` is thrown.
- Laravel immediately returns the custom JSON response.
- The controller method is never executed.

For example:

```php
public function register(RegisterRequest $request)
{
    // This line is reached only after successful validation.

    $validated = $request->validated();

    // Business logic...
}
```

You do not need to write another `if ($validator->fails())` check in the controller.

## 6. Reuse the Validation Response Across Multiple Requests

If your application has multiple API Form Requests, you may find yourself repeating the same `failedValidation()` implementation.

A cleaner approach is to create a shared base request class.

For example:

```php
<?php

namespace App\Http\Requests;

use App\Traits\ApiResponse;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Contracts\Validation\Validator;
use Illuminate\Http\Exceptions\HttpResponseException;

abstract class BaseApiRequest extends FormRequest
{
    use ApiResponse;

    public function authorize(): bool
    {
        return true;
    }

    protected function failedValidation(Validator $validator): void
    {
        throw new HttpResponseException(
            $this->apiError(
                $validator->errors()->first(),
                "500"
            )
        );
    }
}
```

Then let individual requests extend `BaseApiRequest`:

```php
<?php

namespace App\Http\Requests\Auth;

use App\Http\Requests\BaseApiRequest;

class RegisterRequest extends BaseApiRequest
{
    public function rules(): array
    {
        return [
            'address'  => ['required', 'string'],
            'password' => ['required', 'string'],
            'vcode'    => ['required', 'string'],
            'mp_code'  => ['nullable', 'integer'],
        ];
    }
}
```

Now every request that extends `BaseApiRequest` automatically shares the same validation failure response.

You only need to define the validation rules specific to each endpoint.

## Conclusion

Laravel Form Requests provide a clean way to separate input validation from controller business logic.

The key points are:

- Use `php artisan make:request` to generate a Form Request.
- Define validation rules inside `rules()`.
- Use `prepareForValidation()` to normalize input before validation.
- Override `failedValidation()` to customize validation failure responses.
- Reuse your existing `ApiResponse` Trait inside the Form Request.
- Use `HttpResponseException` to stop execution and return a custom response.
- Let Laravel handle validation before the controller method executes.

For projects with multiple API endpoints, creating a shared `BaseApiRequest` is a practical way to avoid repeating validation response logic.

This keeps controllers focused on business logic while maintaining consistent API responses throughout the application.

**One important consideration:** The examples above preserve an HTTP 200 response for compatibility with the existing API response implementation. For new API designs, consider using appropriate HTTP status codes, such as 422 for validation failures, rather than relying only on an application-level error code.