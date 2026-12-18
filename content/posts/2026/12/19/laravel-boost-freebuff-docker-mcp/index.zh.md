+++
title = "在 Docker 环境中使用 Freebuff CLI 集成 Laravel Boost"
slug = "laravel-boost-freebuff-docker-mcp"
date = 2026-12-18
lastmod = 2026-12-18
description = "记录如何通过 Docker 和 MCP 将 Laravel Boost 集成到 Freebuff CLI，解决 PHP 8.5 输出干扰问题，并构建 AI 辅助 Laravel 开发工作流。"
tags = ["Laravel", "Laravel Boost", "Freebuff", "Docker", "MCP", "AI 开发"]
categories = ["Laravel", "Development"]

toc = true

image = "cover.png"
image_alt = "Integrating Laravel Boost with Freebuff CLI using Docker and MCP for AI-assisted Laravel development."
+++

# 在 Docker 环境中使用 Freebuff CLI 集成 Laravel Boost

Laravel Boost 可以为 AI 编码工具提供 Laravel 项目的上下文信息和开发工具。通过 MCP（Model Context Protocol），AI 助手能够访问项目的数据库结构、查询 Laravel 文档、检查应用日志，以及获取其他开发所需的信息。

本文记录如何在 Docker 环境中，将 Laravel Boost 接入 Freebuff CLI，让 AI 助手能够通过 MCP 使用 Laravel 项目中的开发工具。

整个过程主要涉及以下几个部分：

- 在 Laravel 项目中安装和配置 Laravel Boost。
- 通过 Docker 执行 Laravel Boost MCP 服务。
- 在 Freebuff CLI 中配置 MCP Server。
- 解决 PHP 8.5 Deprecated 警告对 MCP 通信的影响。
- 验证 MCP 工具是否正常工作。
- 将 MCP 能力融入日常 Laravel 开发流程。

## 1. 当前环境

本次配置使用的环境如下：

| 项目 | 版本或配置 |
|---|---|
| Laravel | 13.45.0 |
| PHP | 8.5.13 |
| Freebuff CLI | 0.2.39 |
| Docker 容器 | `web_php85` |
| 项目目录 | `/var/www/yingwu-server` |
| 容器运行用户 | `www-data` |
| MCP Transport | stdio |

Laravel 项目运行在 Docker 容器中，而 Freebuff CLI 运行在宿主机上。

因此，这里并不是直接在宿主机执行 Laravel Artisan 命令，而是通过 `docker exec` 进入容器，启动 Laravel Boost 提供的 MCP 服务。

整体调用关系如下：

```text
Freebuff CLI
    |
    | MCP stdio
    |
    v
Docker exec -i
    |
    v
Docker Container: web_php85
    |
    v
PHP Artisan
    |
    v
Laravel Boost MCP Server
    |
    v
Laravel Application
    |
    +-- Database
    +-- Documentation
    +-- Application Logs
    +-- Browser Logs
    +-- Project Information
```

## 2. 安装和配置 Laravel Boost

首先确保 Laravel 项目已经安装 Laravel Boost。

如果项目尚未安装，可以在 Laravel 项目目录中执行：

```bash
composer require laravel/boost --dev
```

然后执行安装命令：

```bash
php artisan boost:install
```

完成安装后，可以通过 Laravel Artisan 命令启动 Boost 提供的 MCP 服务：

```bash
php artisan boost:mcp
```

由于当前 Laravel 项目运行在 Docker 容器中，因此后续需要通过 Docker 执行该命令。

## 3. 在 Docker 容器中启动 MCP Server

当前项目使用的 Docker 容器名称是：

```text
web_php85
```

Laravel 项目目录为：

```text
/var/www/yingwu-server
```

容器中的 PHP-FPM 和应用进程使用 `www-data` 用户运行，因此启动 MCP 服务时也应使用相同的用户，避免文件权限和运行环境不一致。

可以先通过以下命令手动测试：

```bash
docker exec -i \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php artisan boost:mcp
```

这里有几个需要注意的参数：

- `docker exec`：在正在运行的容器中执行命令。
- `-i`：保持标准输入打开，以便 MCP 使用标准输入和标准输出进行通信。
- `-u www-data`：指定容器内的执行用户。
- `-w`：设置 Laravel 项目的工作目录。
- `web_php85`：目标 Docker 容器。
- `php artisan boost:mcp`：启动 Laravel Boost MCP Server。

**这里不要使用 `-t` 或 `-it`。**

MCP 使用 stdio Transport，客户端和服务端通过标准输入、标准输出交换 JSON-RPC 消息。

如果分配 TTY，终端可能会改变标准输入输出的处理方式，从而干扰 MCP 协议通信。因此，在这种场景下使用 `docker exec -i` 即可。

## 4. 配置 Freebuff CLI 的 MCP Server

完成 Docker 命令测试后，就可以将它配置到 Freebuff CLI。

Freebuff 项目级 MCP 配置文件路径为：

```text
.agents/mcp.json
```

在项目中创建或编辑该文件：

```json
{
  "mcpServers": {
    "laravel-boost": {
      "command": "docker",
      "args": [
        "exec",
        "-i",
        "-u",
        "www-data",
        "-w",
        "/var/www/yingwu-server",
        "web_php85",
        "php",
        "-d",
        "display_errors=0",
        "artisan",
        "boost:mcp"
      ]
    }
  }
}
```

配置完成后，Freebuff CLI 就可以通过 Docker 启动 Laravel Boost MCP Server。

这里有几个关键点：

**第一，使用 Docker 命令启动服务。**

```json
"command": "docker"
```

Freebuff 不需要直接访问容器内部的 PHP 环境，而是通过宿主机上的 Docker 命令执行容器内的 Artisan 命令。

**第二，使用 `-i` 保持标准输入。**

```json
"-i"
```

MCP stdio 通信需要保持标准输入可用，因此不能随意删除这个参数。

**第三，指定容器运行用户。**

```json
"-u",
"www-data"
```

让 MCP 服务使用与 Laravel 应用一致的用户运行，避免因为用户不同而产生文件权限问题。

**第四，指定 Laravel 项目目录。**

```json
"-w",
"/var/www/yingwu-server"
```

确保 Artisan 命令在正确的 Laravel 项目目录中执行。

**第五，关闭 PHP 错误显示。**

```json
"-d",
"display_errors=0"
```

这一项主要用于避免 PHP Warning 或 Deprecated 信息输出到标准输出，影响 MCP 协议通信。后面会具体说明这个问题。

另外，宿主机上运行 Freebuff CLI 的用户必须具备执行 Docker 命令的权限。

这里不建议依赖需要交互式输入密码的 `sudo`，因为 MCP Server 通常由客户端自动启动，无法保证存在可供输入密码的交互终端。

## 5. 解决 PHP 8.5 Deprecated 输出干扰 MCP 通信的问题

在实际启动 Laravel Boost MCP Server 时，遇到了一个比较容易忽略的问题。

PHP 8.5 启动过程中出现了 Deprecated 警告：

```text
PHP Deprecated: Qiniu\Config::setZone(): Implicitly marking parameter $z as nullable is deprecated
```

对应的文件位于：

```text
vendor/qiniu/php-sdk/src/Qiniu/Config.php
```

这是 PHP 8.5 对隐式 nullable 参数写法发出的弃用警告。

问题在于，MCP stdio Transport 依赖标准输入和标准输出传递 JSON-RPC 数据。

如果 PHP 在 MCP 协议数据之外，将 Deprecated 或其他调试信息输出到标准输出，就可能导致客户端无法正确解析 MCP 消息。

因此，即使 Laravel Boost 本身可以正常启动，也可能出现 MCP 连接失败或工具调用异常。

### 5.1 临时解决方案

在启动命令中增加：

```bash
php -d display_errors=0 artisan boost:mcp
```

对应的 Docker 命令：

```bash
docker exec -i \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php -d display_errors=0 artisan boost:mcp
```

这样可以避免 PHP 将错误和弃用信息显示到输出流中，减少它们对 MCP stdio 通信的干扰。

需要注意：

`display_errors=0` 只是控制错误信息是否显示，并没有修复 Qiniu SDK 本身的 Deprecated 问题。

如果希望彻底解决这个问题，仍然应该检查并升级相关依赖，或者修复对应 SDK 中不兼容 PHP 8.5 的代码。

对于 MCP 服务而言，保持标准输出干净非常重要。调试信息和错误信息不应该混入 JSON-RPC 协议数据。

## 6. 验证 MCP 连接

完成配置后，重新启动 Freebuff CLI，并检查 Laravel Boost MCP Server 是否成功加载。

首次使用时，Freebuff 可能会提示是否信任项目中的 Agent 配置。

在确认配置文件来源可靠、命令内容符合预期后，可以选择信任。

如果希望通过命令跳过交互式信任确认，也可以使用：

```bash
freebuff --trust-agents
```

之后可以运行：

```bash
freebuff doctor
```

用于检查 Freebuff CLI 的运行环境。

本次环境检查结果为：

```text
9 checks passed
```

检查过程中还出现了重复 PATH folders 的提示，但这并不代表 MCP Server 启动失败。

真正需要关注的是 Laravel Boost MCP Server 是否成功连接，以及对应工具是否可以正常调用。

## 7. Laravel Boost 提供的 MCP 工具

完成连接后，可以通过 Freebuff CLI 使用 Laravel Boost 暴露的工具。

本次实际验证可用的工具包括以下 9 个：

| MCP Tool | 主要用途 |
|---|---|
| `laravel-boost__browser-logs` | 获取浏览器日志 |
| `laravel-boost__database-connections` | 查看数据库连接信息 |
| `laravel-boost__database-query` | 执行数据库查询 |
| `laravel-boost__database-schema` | 获取数据库结构 |
| `laravel-boost__get-absolute-url` | 获取应用绝对 URL |
| `laravel-boost__last-error` | 获取最近一次应用错误 |
| `laravel-boost__read-log-entries` | 读取应用日志 |
| `laravel-boost__record-rule` | 记录项目开发规则 |
| `laravel-boost__search-docs` | 搜索 Laravel 相关文档 |

这些工具让 AI 助手不再只能依赖用户提供的代码片段，而是可以在获得授权的情况下，直接查询 Laravel 项目的实际运行信息。

需要注意，以上列表来自本次环境中实际验证的工具，不应假设其他未列出的工具也已经注册。

## 8. 在 Laravel 开发中使用 MCP

MCP 配置完成后，AI 助手可以结合 Laravel 项目的实际信息完成开发和排错工作。

### 8.1 查询数据库结构

以前让 AI 分析数据库问题时，通常需要手动提供迁移文件、表结构或者 SQL。

现在可以直接使用：

```text
laravel-boost__database-schema
```

让 AI 获取实际数据库结构，再结合业务代码分析问题。

例如：

- 检查某张表有哪些字段。
- 确认字段类型和索引。
- 分析表之间的关联关系。
- 检查代码中的字段名称是否与数据库一致。

这样可以减少因为数据库结构信息不完整而产生的错误判断。

### 8.2 查询数据库

通过：

```text
laravel-boost__database-query
```

可以让 AI 根据实际数据库内容分析问题。

例如，在排查某个业务记录时，可以让 AI 根据表结构构建查询，查看相关数据。

数据库查询应遵循项目的权限和安全要求。尤其是在生产环境中，应谨慎处理数据修改操作，不能因为 AI 可以调用工具就默认允许其执行任意 SQL。

### 8.3 搜索 Laravel 文档

通过：

```text
laravel-boost__search-docs
```

AI 可以搜索 Laravel 相关文档。

这比单纯依赖模型已有知识更有优势，特别是在处理 Laravel 版本差异、框架 API 和特定功能时，可以结合文档内容进行判断。

例如：

- 查询 Laravel 某个功能的使用方式。
- 确认某个 API 的参数和行为。
- 查找框架推荐的实现方式。
- 根据当前项目使用的 Laravel 版本分析问题。

### 8.4 检查应用日志

Laravel 项目出现异常时，可以使用：

```text
laravel-boost__last-error
```

获取最近一次应用错误，也可以使用：

```text
laravel-boost__read-log-entries
```

读取应用日志。

这样在排查问题时，可以让 AI 直接结合实际错误信息分析，而不必每次都手动复制日志。

例如：

```text
检查 Laravel 最近一次错误，
分析异常原因，并结合相关代码给出修复建议。
```

### 8.5 检查浏览器日志

通过：

```text
laravel-boost__browser-logs
```

可以获取浏览器侧的日志信息。

这对于排查前后端交互问题比较有帮助，例如 JavaScript 错误、浏览器控制台异常等。

### 8.6 获取应用绝对 URL

通过：

```text
laravel-boost__get-absolute-url
```

可以获取应用中的绝对 URL。

在需要分析路由、页面地址或者应用链接时，这项能力可以为 AI 提供额外的项目上下文。

## 9. 使用项目级开发规范

除了通过 MCP 获取 Laravel 项目的运行信息，还可以为 AI 助手提供项目级开发规范。

不同项目通常有不同的代码组织方式、命名习惯和业务约定。

如果每次对话都需要重新解释这些规则，会增加沟通成本，也容易产生不一致的代码。

因此，可以将长期有效的项目约定整理成独立的 Markdown 文件。

例如：

```text
.ai/
└── guidelines/
    └── yingwu-conventions.md
```

文件中可以记录：

- 项目目录结构。
- Controller、Service 和 Model 的职责划分。
- 命名规范。
- 数据库操作约定。
- API 响应格式。
- 日志记录规范。
- 特殊业务逻辑说明。

示例：

```markdown
# Yingwu Project Conventions

## General

- Follow the existing project architecture.
- Reuse existing services whenever possible.
- Avoid introducing unnecessary dependencies.

## Laravel

- Keep controllers focused on HTTP request handling.
- Put reusable business logic in service classes.
- Follow the existing model and relationship conventions.

## Database

- Check the actual database schema before writing queries.
- Avoid changing existing database structures without reviewing the impact.

## Code Changes

- Inspect related code before modifying files.
- Keep changes focused on the requested task.
- Follow the existing naming and formatting conventions.
```

这类规范文件可以和项目代码一起提交到 Git 仓库，让团队成员和 AI 助手共享相同的开发约定。

此外，Laravel Boost 还提供了：

```text
laravel-boost__record-rule
```

可以用于记录项目开发规则。

对于已经确认并且具有长期价值的规则，可以通过这一工具沉淀下来，减少重复解释。

如果规则涉及团队级约定，也可以进一步整理到项目自己的 guidelines 文件中。

## 10. 更新 Laravel Boost

如果 Laravel Boost 的配置或相关功能发生变化，可以根据项目需要执行：

```bash
php artisan boost:update
```

更新后应重新检查 MCP Server 是否正常启动，以及原有工具是否仍然可以使用。

对于已经投入日常开发的项目，建议在更新相关依赖或配置后进行一次完整验证，避免工具行为发生变化而影响现有工作流。

## 11. 安全与权限注意事项

将 AI 助手连接到 Laravel 项目后，它能够获取更多实际项目上下文，因此需要注意权限控制。

### Docker 权限

Freebuff 通过宿主机 Docker 命令进入容器。

能够访问 Docker daemon 的用户通常具有较高的系统权限，因此不要随意向不可信用户开放 Docker 操作权限。

### 数据库权限

如果 MCP 工具可以访问数据库，应尽量遵循最小权限原则。

尤其是在生产环境中，应避免让 AI 在没有明确确认的情况下执行数据修改操作。

### 日志与敏感信息

应用日志可能包含：

- 用户信息。
- API Token。
- 请求参数。
- 数据库异常。
- 第三方服务返回内容。

在向 AI 提供日志上下文时，需要注意敏感信息的处理。

### 项目规范

项目级 Agent 配置和开发规范文件也应纳入代码审查。

不要直接信任来源不明的 MCP 配置、脚本或 Agent 指令。

## 12. 总结

通过 Docker 将 Laravel Boost MCP Server 接入 Freebuff CLI，可以让 AI 助手直接获取 Laravel 项目的实际开发上下文。

本次集成的关键点主要有：

1. 使用 `docker exec -i` 在容器中启动 MCP Server。
2. 使用 `www-data` 用户运行 Laravel Artisan 命令，保持与应用运行环境一致。
3. 在 Freebuff 的 `.agents/mcp.json` 中配置 Docker 启动命令。
4. 使用 `display_errors=0` 避免 PHP Deprecated 信息干扰 MCP stdio 通信。
5. 通过 `freebuff doctor` 和实际工具调用验证连接。
6. 利用数据库、文档、日志等 MCP 工具辅助日常 Laravel 开发。
7. 使用项目级 guidelines 和规则记录功能沉淀开发规范。

对于运行在 Docker 中的 Laravel 项目，这种方式不需要将 Laravel 开发环境迁移到宿主机，也不需要单独暴露一个 HTTP MCP 服务。

只要宿主机能够执行 Docker 命令，Freebuff 就可以通过 stdio Transport 启动容器内的 Laravel Boost MCP Server。

最终，AI 助手能够结合项目实际代码、数据库结构、应用日志和开发规范开展工作，让 Laravel 项目的日常开发和问题排查更加高效。