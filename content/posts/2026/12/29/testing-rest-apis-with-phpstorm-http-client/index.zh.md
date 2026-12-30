+++
title = "直接在 PhpStorm 中测试 REST API：内置 HTTP Client 完全指南"
slug = "testing-rest-apis-with-phpstorm-http-client"
date = 2026-12-29T17:47:00+08:00
lastmod = 2026-12-29T17:47:00+08:00
draft = false
description = "介绍如何使用 PhpStorm 内置的 HTTP Client 测试 REST API，涵盖 Scratch File、POST 请求、自定义请求头、环境变量、Token 自动提取以及 Xdebug 调试。"
tags = ["PhpStorm", "PHP", "API 测试", "HTTP Client", "Laravel", "开发工具"]
categories = ["Development"]

toc = true

image = "cover.png"
image_alt = "Testing REST APIs in PhpStorm using the built-in HTTP Client, with HTTP requests, custom headers, JSON responses, and API debugging."

+++

# 直接在 PhpStorm 中测试 REST API：内置 HTTP Client 完全指南

在后端开发过程中，API 接口测试是日常开发工作中非常重要的一部分。

传统情况下，开发人员通常会使用 Postman、Apifox 等第三方工具发送 HTTP 请求、查看响应结果以及验证接口行为。

但如果你已经在使用 PhpStorm，实际上可能不需要再安装其他 API 测试工具。

PhpStorm 内置了一个非常实用的功能：**HTTP Client（HTTP 客户端）**。

它允许开发人员直接在 IDE 中编写、执行和调试 HTTP 请求。

除了常规的 REST API 测试，它还支持自定义请求头、环境变量、JavaScript 自动化断言，甚至可以配合 Xdebug 调试 PHP 后端代码。

对于 PHP 开发人员来说，这是一个能够有效简化开发流程的工具。

## 1. 启用 HTTP Client 插件

在使用 HTTP Client 之前，需要先确认对应的插件已经启用。

具体操作步骤：

1. 打开 PhpStorm 设置，快捷键为 `Ctrl + Alt + S`。
2. 进入 **Plugins → Installed**。
3. 在搜索框中输入 `HTTP Client`。
4. 找到 JetBrains 官方提供的 HTTP Client 插件。
5. 如果插件处于禁用状态，点击 **Enable**。
6. 点击 Apply，如果提示需要重启 IDE，则重启 PhpStorm。

启用之后，PhpStorm 就能够识别 `.http` 和 `.rest` 文件，并提供对应的 HTTP 请求执行功能。

## 2. 创建 HTTP Request Scratch File

如果只是临时测试一个 API，没有必要在项目中专门创建一个测试文件。

PhpStorm 提供了 Scratch Files（临时文件）功能，可以用于临时编写和测试代码。

创建方式：

1. 打开 **New Scratch File**。
2. 在文件类型列表中选择 **HTTP Request**。
3. PhpStorm 会自动打开一个临时 HTTP 请求编辑窗口。

现在就可以直接在编辑器中编写和执行 HTTP 请求了。

这种方式特别适合临时调试接口，不会在项目目录中产生额外文件，也不会影响 Git 版本管理。

## 3. 发送第一个 POST 请求

假设 Laravel 项目中提供了一个接口：

`POST /api/vcode/code`

该接口接收一个名为 `address` 的参数。

可以通过 JSON 格式发送请求：

```http
### 发送验证码

POST http://localhost:8000/api/vcode/code
Content-Type: application/json
Accept: application/json

{
  "address": "test@example.com"
}
```

将请求地址替换成实际的本地开发域名即可。

执行请求：

1. 将光标放在 HTTP 请求代码块中。
2. 点击请求左侧的绿色 Run 按钮。
3. 也可以使用快捷键 `Ctrl + Enter`。
4. 在 Services 窗口中查看接口响应。

PhpStorm 会显示 HTTP 状态码、响应头以及响应正文。

如果需要在同一个文件中测试多个接口，可以使用 `###` 分隔不同的请求。

## 4. 自定义 HTTP 请求头

很多 API 接口需要通过自定义 HTTP Header 来识别客户端应用、设备信息或者平台类型。

例如，某些接口需要模拟 Android 应用发起的请求，而不是使用 HTTP Client 默认的 User-Agent。

这时只需要添加一个 `User-Agent` 请求头：

```http
### 发送验证码（自定义 User-Agent）

POST http://localhost:8000/api/vcode/code
Content-Type: application/json
Accept: application/json
User-Agent: MyCustomApp/1.0.0 (Android 17)

{
  "address": "test@example.com"
}
```

除了 User-Agent，也可以添加其他应用自定义的请求头：

```http
app_client_version: 1.0.0
platform: android
device_key: your-device-key
```

对于需要区分移动端、浏览器或者其他客户端类型的 API，这个功能非常实用。

## 5. 整理复杂的 URL Query 参数

有些 API 接口需要传递大量 Query 参数，特别是移动应用中的登录、身份验证等接口。

例如，一个移动端登录接口可能包含以下参数：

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

如果把所有参数都写在同一行，阅读和维护都会比较困难。

PhpStorm HTTP Client 支持将 URL 参数按照多行形式组织。

例如：

```http
### 移动端登录接口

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

这种方式可以让复杂的请求结构更加清晰，也方便后续修改某个参数。

**注意：** 多行 URL 需要遵循 PhpStorm HTTP Client 的 URL 续行语法，确保所有 Query 参数都属于同一个请求 URL。

## 6. 使用变量简化请求配置

如果多个 API 请求使用相同的域名或者 User-Agent，可以通过定义变量减少重复配置。

例如：

```http
@host = http://localhost:8000
@ua = MyCustomApp/1.0.0 (Android 17)

### 发送验证码

POST {{host}}/api/vcode/code
Content-Type: application/json
Accept: application/json
User-Agent: {{ua}}

{
  "address": "test@example.com"
}

### 用户登录

POST {{host}}/api/login
Content-Type: application/json
Accept: application/json
User-Agent: {{ua}}

{
  "address": "test@example.com",
  "vcode": "123456"
}
```

这样，当需要切换开发环境或者修改客户端信息时，只需要修改变量定义即可。

不需要逐个修改每一个 API 请求。

## 7. 配置多个运行环境

对于同时拥有本地环境、测试环境和生产环境的项目，PhpStorm 还支持通过 `http-client.env.json` 管理不同环境的配置。

在项目目录中创建：

`http-client.env.json`

内容如下：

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

然后在 `.http` 文件中引用环境变量：

```http
### 用户登录

POST {{host}}/api/login
Content-Type: application/json
Accept: application/json
User-Agent: {{ua}}

{
  "address": "test@example.com",
  "vcode": "123456"
}
```

PhpStorm 会在 HTTP Client 界面中提供环境选择器。

可以直接切换 local、testing 和 production 环境，而不需要修改 HTTP 请求本身。

需要注意的是，不要将生产环境的账号密码、Access Token 或其他敏感信息直接提交到 Git 仓库。

## 8. 自动提取登录 Token

HTTP Client 还有一个非常实用的功能，就是支持在 HTTP 请求执行完成后运行 JavaScript 脚本。

例如，假设登录接口返回以下 JSON：

```json
{
  "code": 200,
  "data": {
    "token": "example-access-token"
  }
}
```

可以通过 JavaScript 自动提取 Token，并保存为全局变量：

```http
### 用户登录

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

接下来，其他接口就可以直接使用这个 Token：

```http
### 获取用户信息

GET {{host}}/api/user/info
Accept: application/json
Authorization: Bearer {{token}}
```

这样就不需要每次登录后手动复制 Token，再粘贴到其他接口的请求头中了。

实际使用时，需要根据登录接口真实返回的 JSON 结构调整 Token 的提取路径。

## 9. 使用动态变量生成测试数据

PhpStorm HTTP Client 还提供了一些内置动态变量。

常用的动态变量包括：

| 变量 | 说明 |
| --- | --- |
| `{{$uuid}}` | 生成 UUID |
| `{{$timestamp}}` | 生成 Unix 时间戳（秒） |
| `{{$random.email}}` | 生成随机邮箱地址 |

这些变量在测试注册、验证码以及其他需要唯一参数的接口时非常有用。

例如：

```http
### 用户注册

POST {{host}}/api/register
Content-Type: application/json

{
  "address": "{{$random.email}}"
}
```

如果接口要求毫秒级时间戳，可以使用：

```http
timestamp={{$timestamp}}000
```

需要注意，生成的时间戳格式必须与后端接口的实际要求一致。

## 10. 配合 Xdebug 调试 Laravel API

对于 PHP 开发人员来说，HTTP Client 还有一个非常实用的优势：可以与 Xdebug 配合使用。

发送 HTTP 请求的同时，可以直接触发 Laravel 控制器中的断点。

基本使用流程：

1. 在 PHP 环境中正确配置 Xdebug。
2. 在 PhpStorm 中开启 PHP Debug 监听。
3. 在 Laravel Controller 中设置断点。
4. 使用 HTTP Client 执行对应的 API 请求。
5. 当程序执行到断点时，PhpStorm 会自动暂停。

通过这种方式，可以直接检查：

- HTTP 请求参数。
- Middleware 中间件的执行过程。
- Service 服务类的调用。
- 业务逻辑执行结果。
- 数据库操作和异常信息。

整个过程不需要在 PhpStorm 和其他 API 测试工具之间来回切换。

## 11. 为什么选择 PhpStorm HTTP Client？

对于已经习惯使用 PhpStorm 进行开发的程序员来说，内置 HTTP Client 有很多实际优势：

- **无需额外安装应用：** 可以直接在 IDE 中管理和执行 HTTP 请求。
- **轻量化开发流程：** 不需要额外启动独立的 API 测试软件。
- **方便版本管理：** `.http` 文件是普通文本文件，可以直接提交到 Git。
- **配置复用：** 通过变量和环境配置减少重复工作。
- **集成调试能力：** 可以直接触发 PHP 项目中的 Xdebug 断点。
- **自动化测试：** 支持使用 JavaScript 验证响应结果，并提取数据供后续请求使用。

当然，它并不一定能够完全替代 Postman 或 Apifox 的所有功能，但对于日常 API 开发、接口调试和基本自动化测试来说，已经能够满足很多使用场景。

## 总结

PhpStorm 内置的 HTTP Client 是一个非常实用的开发工具。

从简单的 GET、POST 请求，到复杂的移动端 API 鉴权、自定义 User-Agent、环境切换以及 Token 自动提取，它都提供了非常方便的解决方案。

对于 Laravel 和 PHP 开发人员来说，再结合 Xdebug 使用，可以进一步提升日常开发和接口调试的效率。

有时候，最好的开发工具其实早就包含在你每天使用的 IDE 里面了。