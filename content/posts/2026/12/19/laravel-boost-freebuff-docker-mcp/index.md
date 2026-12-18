+++
title = "Integrating Laravel Boost with Freebuff CLI in a Docker Environment"
slug = "laravel-boost-freebuff-docker-mcp"
date = 2026-12-19T10:00:00+08:00
lastmod = 2026-12-19T10:00:00+08:00
description = "A practical guide to integrating Laravel Boost with Freebuff CLI through Docker and MCP, troubleshooting PHP 8.5 output issues, and building an AI-assisted Laravel development workflow."
tags = ["Laravel", "Laravel Boost", "Freebuff", "Docker", "MCP", "AI Development"]
categories = ["Laravel", "Development"]

toc = true

image = "cover.png"
image_alt = "Integrating Laravel Boost with Freebuff CLI using Docker and MCP for AI-assisted Laravel development."

+++

# Integrating Laravel Boost with Freebuff CLI in a Docker Environment

Laravel Boost is an AI development toolkit officially provided by the Laravel team. It connects AI coding assistants to real Laravel project information through the Model Context Protocol (MCP), project guidelines, and skills.

Instead of relying entirely on the AI model's training knowledge, Laravel Boost allows coding agents to inspect actual database schemas, read application logs, execute project-specific tools, and retrieve documentation relevant to the installed Laravel version.

In this article, I'll walk through integrating Laravel Boost with Freebuff CLI in a Docker-based Laravel environment, including configuration, troubleshooting, connection verification, and practical development workflows.

## 1. Understanding Laravel Boost

Laravel Boost provides several capabilities that help AI coding assistants understand and work with Laravel applications.

Its main features include:

- **Project inspection:** Access database schemas, database connections, routes, application configuration, and other project information.
- **Documentation retrieval:** Search Laravel and ecosystem documentation relevant to the installed dependency versions.
- **Error diagnosis:** Read Laravel application logs and browser console logs.
- **Guidelines:** Provide project-specific coding conventions to AI assistants.
- **Skills:** Provide reusable instructions for specific development tasks.
- **MCP integration:** Expose Laravel-specific tools to compatible AI coding agents.

The main advantage is that AI can work with actual project information instead of guessing database fields, application behavior, or framework APIs.

## 2. Installing Laravel Boost

Laravel Boost should be installed as a development dependency.

Since my Laravel application runs inside Docker, all installation commands need to be executed inside the PHP container.

My environment uses the following configuration:

| Component | Configuration |
|---|---|
| AI coding assistant | Freebuff CLI |
| Framework | Laravel 13.45.0 |
| PHP | 8.5.13 |
| Container | web_php85 |
| Container user | www-data |
| Application directory | /var/www/yingwu-server |
| MCP transport | stdio |

Install Laravel Boost:

```bash
sudo docker exec -it \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  composer require laravel/boost --dev
```

Initialize Laravel Boost:

```bash
sudo docker exec -it \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php artisan boost:install
```

During initialization, select the AI assistant integrations and components you want to configure.

For Freebuff, selecting a compatible agent configuration such as Codex or Claude Code can generate general agent instructions, including `AGENTS.md`.

The generated files may include:

- `.mcp.json`
- `AGENTS.md`
- `CLAUDE.md`
- `.ai/`

The exact generated files depend on the selected integrations.

## 3. Connecting Freebuff to Laravel Boost Through Docker

Freebuff runs on the host machine, while Laravel Boost runs inside the PHP container.

Therefore, Freebuff needs a command that can start the MCP server inside Docker.

My original Docker command looks like this:

```bash
sudo docker exec -it \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php artisan boost:install
```

The important parameters are:

| Parameter | Purpose |
|---|---|
| `docker exec` | Execute a command inside an existing container |
| `-i` | Keep standard input open |
| `-t` | Allocate a pseudo-terminal |
| `-u www-data` | Run the process as the www-data user |
| `-w` | Set the working directory |
| `web_php85` | Target PHP container |

For MCP communication, the `-t` parameter must be removed.

MCP uses standard input and standard output for communication. Allocating a pseudo-terminal can interfere with this communication.

The correct Docker command is:

```bash
docker exec -i \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php artisan boost:mcp
```

### 3.1 Configuring Freebuff MCP

Create the following directory in the Laravel project root:

```bash
mkdir -p .agents
```

Create `.agents/mcp.json` with the following configuration:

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

This configuration tells Freebuff to:

1. Execute Docker on the host machine.
2. Connect to the `web_php85` container.
3. Run the process as `www-data`.
4. Switch to `/var/www/yingwu-server`.
5. Start Laravel Boost's MCP server.

The `-d display_errors=0` parameter will be explained in the troubleshooting section.

**Important:** The host account running Freebuff must have permission to access the Docker daemon. If Docker requires `sudo`, an interactive password prompt cannot be handled reliably by an MCP stdio process. Use an appropriately restricted non-interactive permission configuration if necessary.

### 3.2 Why Not Use a Symbolic Link?

Initially, I tried to avoid maintaining two MCP configuration files by creating a symbolic link:

```bash
ln -s ../.mcp.json .agents/mcp.json
```

The relative path is important because the link is located inside `.agents/`.

However, during troubleshooting, I replaced the symbolic link with a regular file to eliminate file-loading compatibility as a possible source of problems.

The final configuration uses:

```bash
cp .mcp.json .agents/mcp.json
```

Keeping `.agents/mcp.json` as a regular file also makes it easier to isolate configuration-related problems.

## 4. Troubleshooting PHP 8.5 Deprecated Warnings

One of the most important issues I encountered was that Freebuff exited immediately after accepting the MCP configuration.

Running the MCP command manually revealed this warning:

```text
Deprecated: Qiniu\Config::__construct():
Implicitly marking parameter $z as nullable is deprecated,
the explicit nullable type must be used instead
```

The warning originated from:

```text
vendor/qiniu/php-sdk/src/Qiniu/Config.php
```

This was related to PHP 8.5 reporting deprecated behavior in the installed Qiniu SDK.

### 4.1 Why Can This Break MCP?

MCP using stdio relies on standard input and standard output for JSON-RPC communication.

The standard output stream must contain valid protocol messages rather than arbitrary application output.

If PHP prints a Deprecated warning to stdout before the MCP server starts communicating, the client may fail to parse the protocol messages.

This can cause the MCP connection to fail even though the underlying Artisan command can run.

### 4.2 Fixing the Problem

PHP provides command-line configuration options through `-d`.

Add the following option:

```bash
-d display_errors=0
```

The complete command becomes:

```bash
docker exec -i \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php -d display_errors=0 \
  artisan boost:mcp
```

This prevents PHP from displaying runtime warnings directly in the output stream.

It does not fix the underlying deprecated code in the Qiniu SDK. That should be addressed separately by updating or correcting the incompatible dependency.

The important point is to keep diagnostic output away from the MCP protocol stream.

### 4.3 Test the Command Manually

Before starting Freebuff, execute the exact command manually:

```bash
docker exec -i \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php -d display_errors=0 \
  artisan boost:mcp
```

If the command starts without displaying warnings and remains running while waiting for MCP input, the server process has started.

Press `Ctrl + C` to terminate this manual test.

This confirms that the Docker command itself can start the MCP server, although a complete client connection test is still required.

## 5. Starting and Diagnosing Freebuff

After configuring the MCP server, start Freebuff from the host machine in the Laravel project root:

```bash
freebuff
```

On the first launch, Freebuff may display a repository trust prompt:

```text
freebuff found agent files in this repository it has not run before:

.agents
mcp.json: would start
laravel-boost: docker exec ...

These run with your permissions and can read your environment.

Load and run these? [y/N]
```

Only approve this prompt if you trust the repository and its agent configuration.

Alternatively, use:

```bash
freebuff --trust-agents
```

This option skips the interactive trust confirmation.

**Do not immediately press `Ctrl + C` if the interface appears blank.**

Starting the MCP server inside Docker and initializing the Freebuff interface may take some time. Wait for the interactive interface to appear.

### 5.1 Running Freebuff Diagnostics

If Freebuff exits unexpectedly, run its built-in diagnostic command:

```bash
freebuff doctor
```

In my environment, the diagnostic output was:

```text
Freebuff doctor
Freebuff CLI 0.2.39 on linux x64

[NOTE] 12 folders appear more than once on your PATH

No problems found. 9 checks passed.
```

The duplicated PATH entries were informational and did not prevent Freebuff from running.

You can also inspect the supported command-line options:

```bash
freebuff --help
```

The version I used supports:

- `freebuff login`
- `freebuff doctor`
- `freebuff --continue`
- `freebuff --trust-agents`

## 6. Verifying the Laravel Boost MCP Connection

A running Freebuff interface does not necessarily mean Laravel Boost has connected successfully.

The correct way to verify the integration is to ask Freebuff to list its available MCP tools.

For example:

```text
List all currently available built-in tools and MCP tools.
Show their complete names without filtering.
```

In my environment, Freebuff reported 18 built-in tools and 9 Laravel Boost MCP tools.

The Laravel Boost tools were:

| Tool | Purpose |
|---|---|
| `laravel-boost__browser-logs` | Read browser console logs |
| `laravel-boost__database-connections` | Inspect database connections |
| `laravel-boost__database-query` | Execute database queries |
| `laravel-boost__database-schema` | Inspect database schemas |
| `laravel-boost__get-absolute-url` | Generate absolute URLs |
| `laravel-boost__last-error` | Retrieve the latest application error |
| `laravel-boost__read-log-entries` | Read application log entries |
| `laravel-boost__record-rule` | Record project-specific rules |
| `laravel-boost__search-docs` | Search relevant documentation |

One important detail: `application-info` was not present in the actual MCP tool list.

An earlier test failed because I requested a tool that was not exposed by my installed Laravel Boost integration.

This does not mean the MCP connection failed.

When testing an MCP integration, always use the actual tools exposed by the connected server rather than assuming that a tool exists based on an older tutorial or example.

### 6.1 Verify Real Database Access

To confirm that Freebuff is using Laravel Boost rather than simply executing shell commands, explicitly request the database schema tool:

```text
Please call laravel-boost__database-schema.

Show me the actual database tables and their columns
from the running Laravel application.
```

You should see a Laravel Boost tool invocation and receive information from the actual database.

You can also test the database connections tool:

```text
Please call laravel-boost__database-connections.

Show the database connections configured in the running application.
```

### 6.2 Verify Documentation Retrieval

Test the documentation search tool:

```text
Use laravel-boost__search-docs to find the
Laravel 13 documentation about database transactions.
Summarize the recommended implementation.
```

### 6.3 Verify Application Log Access

Test the logging tools:

```text
Use laravel-boost__last-error to check the latest
Laravel application error.

If necessary, use laravel-boost__read-log-entries
to inspect the related log entries.
```

If these requests trigger the corresponding MCP tools and return information from the running application, the integration is working.

## 7. Practical Laravel Development Workflows

After successfully connecting Freebuff and Laravel Boost, AI-assisted development becomes much more useful.

Instead of asking an AI assistant to generate code immediately, I recommend following this workflow:

1. Inspect the existing project.
2. Read the actual database schema.
3. Search documentation for the installed Laravel version.
4. Review the existing implementation.
5. Generate or modify code.
6. Verify the result against the real application.

Here are several practical prompts.

### 7.1 Developing Business Features

For example, when implementing an order refund feature:

```text
I want to implement an order refund feature.

First, use laravel-boost__database-schema
to inspect the actual orders table and related tables.

Check the existing fields, indexes, and relationships.

Then use laravel-boost__search-docs to find
the recommended Laravel 13 approaches for
Form Requests and database transactions.

Finally, review the existing controller and service
implementations before generating the migration,
model relationships, validation rules, and service code.

Follow the existing project conventions.
Do not invent database fields or relationships.
```

This helps prevent AI from generating code based on nonexistent columns or outdated Laravel APIs.

### 7.2 Debugging HTTP 500 Errors

When an API returns an HTTP 500 error:

```text
The API just returned an HTTP 500 error.

Use laravel-boost__last-error and
laravel-boost__read-log-entries to inspect
the latest Laravel exception and stack trace.

If necessary, use laravel-boost__database-query
to verify the relevant test data.

Identify the root cause and suggest a fix.
Do not modify code until you explain the problem.
```

This is much more efficient than manually searching through large Laravel log files.

### 7.3 Database Performance Analysis

For database investigation:

```text
Use laravel-boost__database-schema to inspect
the indexes on the users and records tables.

Then use laravel-boost__database-query to count
records with abnormal statuses from the last seven days.

Analyze possible query performance issues
and suggest appropriate database indexes.

Do not modify the database.
```

The important distinction is that the analysis should be based on the actual database structure rather than assumptions.

### 7.4 Checking Laravel 13 Documentation

When working with framework features:

```text
Use laravel-boost__search-docs to find the
Laravel 13 documentation about cache locks,
queue middleware, and route model binding.

Compare the recommended approaches with
the existing implementation in this project.

Suggest a refactoring that follows current
Laravel 13 conventions.
```

This is particularly useful when working with newer Laravel versions, where older tutorials may contain outdated APIs.

### 7.5 Debugging Frontend Integration

Laravel Boost can also help investigate browser-side problems.

For example:

```text
The form submission is not working.

Use laravel-boost__browser-logs to inspect
the browser console errors.

Also use laravel-boost__get-absolute-url
to verify the full URL of the corresponding route.

Explain the possible cause and suggest a fix.
```

## 8. Managing Team-Specific Coding Guidelines

Laravel Boost is not just about accessing application information.

Another important capability is maintaining project-specific coding conventions so that AI-generated code remains consistent across different development sessions.

There are two ways to manage these rules.

### 8.1 Recording Rules Through MCP

The simplest approach is to use:

```text
laravel-boost__record-rule
```

For example, suppose your project requires all API responses to follow a unified response format.

You can tell Freebuff:

```text
From now on, all successful API responses
in this project must use:

ApiResponse::success($data)

Paginated responses must use:

ApiResponse::paginate($paginator)

Do not return raw arrays or use
response()->json() directly.

Please call laravel-boost__record-rule
to record this project convention.
```

This allows you to turn corrections made during development into reusable project rules.

### 8.2 Writing Guidelines Manually

For more structured team conventions, create a Markdown file inside:

```text
.ai/guidelines/
```

For example:

```text
.ai/guidelines/yingwu-conventions.md
```

A sample guideline file:

```markdown
# Yingwu Server Development Guidelines

## 1. Architecture and Directory Structure

- Keep controllers inside app/Http/Controllers
  focused on handling requests and responses.
- Controllers should delegate business logic to
  the Service layer.
- Avoid complex Eloquent queries directly
  inside controllers.
- Put core business logic inside app/Services/.
- Organize services by business domain.

## 2. Database and Query Conventions

- Use DB::transaction() for operations
  involving multiple related writes.
- Avoid N+1 queries.
- Use with() to eager-load relationships
  in list endpoints.
- Store monetary values as integers
  representing the smallest currency unit.
- Avoid floating-point calculations for money.

## 3. PHP 8.5 and Laravel 13

- New PHP files should declare
  declare(strict_types=1);
- Prefer constructor property promotion.
- Use explicit parameter and return types.
- Follow current Laravel 13 conventions.

## 4. API Response Conventions

- Use ApiResponse::success($data)
  for successful API responses.
- Use ApiResponse::paginate($paginator)
  for paginated responses.
- Avoid returning raw arrays or calling
  response()->json() directly.

## 5. File Uploads

- Use the existing Qiniu upload abstraction.
- Do not introduce a separate upload
  implementation without a clear requirement.
- Follow existing file storage conventions.
```

This example should be adapted to the actual project implementation before being adopted as a team-wide standard.

### 8.3 Synchronizing Guidelines

After adding or changing guidelines, synchronize Laravel Boost:

```bash
sudo docker exec -it \
  -u www-data \
  -w /var/www/yingwu-server \
  web_php85 \
  php artisan boost:update
```

This updates the generated AI guidelines and skills based on the current project dependencies.

If you manually maintain an `AGENTS.md` file or another agent instruction file, make sure it remains synchronized with the generated guidelines.

## 9. Recommended Maintenance Practices

Once the integration is working, a few practices can make it more reliable.

### Keep Project Guidelines in Git

I recommend committing the `.ai/` directory to Git.

This allows other developers to share the same project conventions, regardless of whether they use Freebuff, Cursor, Claude Code, or another compatible assistant.

### Update Boost After Dependency Changes

Whenever Laravel or important ecosystem packages are upgraded, run:

```bash
php artisan boost:update
```

This helps keep the generated documentation references, guidelines, and skills aligned with the current project dependencies.

### Verify MCP Tools After Configuration Changes

If you change the MCP configuration, update the container, or upgrade Laravel Boost, check the available tools again.

Do not assume that tool names or available capabilities remain identical across versions.

### Review AI-Generated Code

Laravel Boost provides better context, but it does not guarantee that generated code is correct.

Always review:

- Database migrations.
- SQL queries.
- Authorization and validation rules.
- Transaction boundaries.
- API response formats.
- Changes to production data.

Also, only trust MCP configurations from repositories you control or have reviewed. MCP processes run with the permissions of the account that starts them.

## 10. Final Thoughts

Integrating Laravel Boost with Freebuff CLI through Docker requires a little more configuration than running everything directly on the host machine.

The most important details I encountered were:

1. Install Laravel Boost inside the PHP container.
2. Configure Freebuff to launch `php artisan boost:mcp` through Docker.
3. Use `docker exec -i` instead of `docker exec -it` for stdio communication.
4. Run the MCP process with the correct container user and working directory.
5. Prevent PHP Deprecated warnings from polluting the MCP output.
6. Use a valid `.agents/mcp.json` configuration.
7. Verify the actual MCP tools instead of assuming their names.
8. Maintain reusable project guidelines for consistent AI-generated code.

The real value of this setup is not simply having an AI assistant that can read source files.

It is giving the assistant access to the actual Laravel application environment, including database schemas, application logs, and version-specific documentation.

By combining Laravel Boost, Docker, and Freebuff, AI-assisted development can become much more context-aware, consistent, and practical for real-world Laravel projects.