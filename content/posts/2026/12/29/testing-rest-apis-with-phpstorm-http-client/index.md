+++
title = "Testing REST APIs Directly in PhpStorm with the Built-in HTTP Client"
slug = "testing-rest-apis-with-phpstorm-http-client"
date = 2026-12-29T16:37:00+08:00
lastmod = 2026-12-29T16:37:00+08:00
draft = false
description = "Learn how to test REST APIs directly in PhpStorm using its built-in HTTP Client, including Scratch Files, custom headers, query parameters, and reusable request configurations."
tags = ["PhpStorm", "PHP", "API Testing", "HTTP Client", "Laravel", "Developer Tools"]
categories = ["Development"]

toc = true

image = "cover.png"
image_alt = "Testing REST APIs in PhpStorm using the built-in HTTP Client, with HTTP requests, custom headers, JSON responses, and API debugging."

+++

# Testing REST APIs Directly in PhpStorm with the Built-in HTTP Client

When developing backend applications, testing APIs is an essential part of the development workflow.

Traditionally, developers often rely on external tools such as Postman or Apifox to send HTTP requests, inspect responses, and verify API behavior.

However, if you are already using PhpStorm, you may not need another application.

PhpStorm provides a built-in **HTTP Client** that allows developers to write, execute, and debug HTTP requests directly inside the IDE.

It supports REST API testing, custom request headers, environment variables, JavaScript-based assertions, and even integration with Xdebug.

This makes it a convenient solution for PHP developers who want to keep their API testing workflow inside their development environment.

## 1. Enable the HTTP Client Plugin

Before using the HTTP Client, make sure the corresponding plugin is enabled.

1. Open PhpStorm Settings using `Ctrl + Alt + S`.
2. Navigate to **Plugins → Installed**.
3. Search for `HTTP Client`.
4. Find the official JetBrains HTTP Client plugin.
5. Click **Enable** if it is currently disabled.
6. Apply the changes and restart PhpStorm if necessary.

Once enabled, PhpStorm can recognize `.http` and `.rest` files and provide request execution features.

## 2. Create an HTTP Request Scratch File

You do not need to create a permanent file inside your project just to test an API.

PhpStorm supports Scratch Files, which are temporary files designed for experimenting and testing.

To create one:

1. Open the **New Scratch File** action.
2. Select **HTTP Request** from the available file types.
3. PhpStorm opens a temporary HTTP request editor.

You can now write and execute HTTP requests directly.

This is particularly useful when testing APIs without adding temporary test files to your Git repository.

## 3. Send Your First POST Request

Suppose a Laravel application provides the following API endpoint:

`POST /api/vcode/code`

The endpoint accepts an `address` parameter.

You can test it using JSON:

```http
### Send Verification Code

POST http://localhost:8000/api/vcode/code
Content-Type: application/json
Accept: application/json

{
  "address": "test@example.com"
}
```

Replace the hostname with your actual local development domain.

To execute the request:

1. Place the cursor inside the request.
2. Click the green Run icon next to the request.
3. Alternatively, use `Ctrl + Enter`.
4. Inspect the response in the Services window.

PhpStorm displays the HTTP status code, response headers, and response body.

You can also separate multiple requests in the same file using `###`.

## 4. Customize Request Headers

Many APIs require custom HTTP headers to identify the client application, device, or platform.

For example, you may need to simulate an Android application rather than sending requests with the default HTTP Client User-Agent.

Simply add a `User-Agent` header:

```http
### Send Verification Code with Custom User-Agent

POST http://localhost:8000/api/vcode/code
Content-Type: application/json
Accept: application/json
User-Agent: MyCustomApp/1.0.0 (Android 17)

{
  "address": "test@example.com"
}
```

You can also add other application-specific headers:

```http
app_client_version: 1.0.0
platform: android
device_key: your-device-key
```

This is particularly useful when testing APIs that apply different validation rules to mobile applications, browsers, or other client types.

## 5. Organize Long Query Parameters

Some API endpoints require many query parameters, especially authentication interfaces used by mobile applications.

For example, a login API might contain parameters such as:

- `device_key`
- `timezone`
- `os_version`
- `format`
- `sign`
- `app_client_version`
- `nonce`
- `version`
- `platform`
- `access_token`
- `app_channel`
- `timestamp`

Instead of putting everything on one line, you can organize the request parameters across multiple lines.

Example:

```http
### Mobile Application Login

POST http://localhost:8000/api/login
    ?device_key=85fe93fd8ba69a40
    &timezone=8
    &os_version=17
    &format=json
    &sign=8801fb457633af4959b9ffd8dcbd9a66
    &app_client_version=1.0.0
    &nonce=27583059-652a-47d2-8b99-c278b330b775
    &version=v1
    &platform=android
    &access_token=
    &app_channel=unknown
    &app_name=demo
    &device_key_new=
    &is_new_user=0
    &width=1080
    &height=2424
    &hardware=sdk_gphone16k_arm64
    &timestamp=1798523742602

Content-Type: application/json
Accept: application/json
User-Agent: MyCustomApp/1.0.0 (Android 17)

{
  "address": "test@example.com",
  "vcode": "123456"
}
```

This approach makes complex requests much easier to read and maintain.

**Note:** When using multiline request URLs, follow PhpStorm HTTP Client's URL continuation syntax and ensure the query parameters remain part of the request URL.

## 6. Use Variables to Simplify Requests

If multiple API requests share the same hostname or User-Agent, defining reusable variables can significantly reduce duplication.

For example:

```http
@host = http://localhost:8000
@ua = MyCustomApp/1.0.0 (Android 17)

### Send Verification Code

POST {{host}}/api/vcode/code
Content-Type: application/json
Accept: application/json
User-Agent: {{ua}}

{
  "address": "test@example.com"
}

### User Login

POST {{host}}/api/login
Content-Type: application/json
Accept: application/json
User-Agent: {{ua}}

{
  "address": "test@example.com",
  "vcode": "123456"
}
```

Now, you only need to update the variable definition when changing the development environment or client information.

## 7. Configure Multiple Environments

For projects with local, testing, and production environments, PhpStorm supports environment configuration through `http-client.env.json`.

Create this file in your project directory:

```json
{
  "local": {
    "host": "http://localhost:8000",
    "ua": "MyCustomApp/1.0.0 (Android 17)"
  },
  "testing": {
    "host": "https://test.example.com",
    "ua": "MyCustomApp/1.0.0 (Android 17)"
  },
  "production": {
    "host": "https://api.example.com",
    "ua": "MyCustomApp/1.0.0 (Android 17)"
  }
}
```

Then reference the environment variables in your `.http` file:

```http
### User Login

POST {{host}}/api/login
Content-Type: application/json
Accept: application/json
User-Agent: {{ua}}

{
  "address": "test@example.com",
  "vcode": "123456"
}
```

PhpStorm provides an environment selector in the HTTP Client interface.

You can switch between local, testing, and production environments without modifying the request itself.

For security, avoid committing production credentials, access tokens, or other sensitive values to version control.

## 8. Extract Authentication Tokens Automatically

Another useful feature is the ability to execute JavaScript scripts after an HTTP request.

For example, suppose your login API returns:

```json
{
  "code": 200,
  "data": {
    "token": "example-access-token"
  }
}
```

You can automatically extract the token and save it as a global variable:

```http
### Login

POST {{host}}/api/login
Content-Type: application/json

{
  "address": "test@example.com",
  "password": "123456"
}

> {%
    client.global.set("token", response.body.data.token);
%}
```

Then reuse the token in subsequent requests:

```http
### Get User Information

GET {{host}}/api/user/info
Accept: application/json
Authorization: Bearer {{token}}
```

This eliminates the need to manually copy authentication tokens between requests.

The actual extraction path should match your API response structure.

## 9. Use Dynamic Variables

PhpStorm HTTP Client also provides built-in dynamic variables.

Some useful examples include:

| Variable | Description |
| --- | --- |
| `{{$uuid}}` | Generates a UUID |
| `{{$timestamp}}` | Generates a Unix timestamp in seconds |
| `{{$random.email}}` | Generates a random email address |

These variables are useful when testing registration, verification, and other APIs that require unique values.

For example:

```http
### Register User

POST {{host}}/api/register
Content-Type: application/json

{
  "address": "{{$random.email}}"
}
```

For APIs that require millisecond timestamps, you can use:

```http
timestamp={{$timestamp}}000
```

Make sure the generated value matches the timestamp format expected by your backend.

## 10. Debug Laravel APIs with Xdebug

One particularly useful advantage for PHP developers is the ability to combine PhpStorm HTTP Client with Xdebug.

You can send an HTTP request directly from the IDE while debugging the corresponding Laravel controller.

A typical workflow is:

1. Configure Xdebug in your PHP environment.
2. Enable PhpStorm listening for PHP debug connections.
3. Set a breakpoint inside your Laravel controller.
4. Execute the API request using HTTP Client.
5. PhpStorm pauses execution when the breakpoint is reached.

This allows you to inspect request parameters, middleware execution, service dependencies, and application logic without switching between multiple applications.

## 11. Why Use PhpStorm HTTP Client?

For developers who already spend most of their time in PhpStorm, the built-in HTTP Client offers several practical advantages.

- **No additional application:** API requests can be managed directly inside the IDE.
- **Lightweight workflow:** No need to run a separate API testing application.
- **Version control friendly:** `.http` files are plain text and can be committed to Git.
- **Reusable configurations:** Variables and environment files reduce repetitive configuration.
- **Debugging integration:** Requests can trigger Xdebug breakpoints in PHP applications.
- **Automated testing:** JavaScript scripts can validate responses and extract values for subsequent requests.

It is not necessarily a complete replacement for every feature in Postman or Apifox, but it covers many everyday API development and debugging scenarios.

## Conclusion

PhpStorm's built-in HTTP Client is a surprisingly powerful tool for backend developers.

From simple GET and POST requests to complex mobile API authentication, custom User-Agent headers, environment switching, and automatic token extraction, it provides a convenient way to test APIs without leaving the IDE.

For Laravel and PHP developers, combining HTTP Client with Xdebug makes the development and debugging workflow even more efficient.

Sometimes, the best development tools are already included in the IDE you use every day.