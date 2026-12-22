+++
title = "MantisBT Customization Migration: Security Auditing and Plugin-Based Development"
slug = "mantisbt-customization-migration-security-audit-plugin-development"
date = 2026-12-22T10:00:00+08:00
lastmod = 2026-12-22T10:00:00+08:00
description = "A practical guide to auditing a compromised MantisBT installation, identifying legacy customizations, migrating historical data, and replacing core modifications with custom plugins."
tags = ["MantisBT", "PHP", "Security", "Plugin Development", "Migration"]
categories = ["Development"]
draft = false

toc = true

image = "cover.png"
image_alt = "MantisBT security audit and plugin-based migration from legacy customizations to a cleaner, safer architecture."

+++

# MantisBT Customization Migration: Security Auditing and Plugin-Based Development

## Introduction

When migrating an existing MantisBT installation to a new server, deploying a fresh copy of the official source code is generally safer than copying the entire application directory from the old environment.

However, this approach introduces another challenge: existing installations often contain years of undocumented customizations.

These modifications may include:

- Custom image-pasting functionality in issue descriptions.
- Historical image rendering logic.
- Enterprise WeChat authentication.
- Custom email notification behavior.
- Application-specific configuration changes.
- Additional scripts and third-party dependencies.

If the old server has been compromised, copying its modified files directly into the new installation introduces a serious security risk.

A safer migration strategy is to compare the old installation against a clean official release, identify legitimate business modifications, and migrate them individually.

This article describes a practical approach based on migrating a MantisBT 2.6.0 installation.

## 1. Prepare a Clean MantisBT Source Code Reference

Before auditing the old installation, obtain a clean copy of the same MantisBT version.

Using the same version is important because differences between software releases can otherwise be mistaken for custom modifications.

For example, extract the official MantisBT 2.6.0 source code into a temporary directory:

```bash
mkdir -p /tmp/audit
cd /tmp/audit

tar -xzf mantisbt-release-2.6.0.tar.gz
```

Assume the directory structure looks like this:

```text
/tmp/audit/
├── mantisbt-release-2.6.0/
└── ...
```

Keep this directory unchanged. It will serve as the reference when comparing the old installation.

## 2. Identify Modified and Additional Files

Use `diff -rq` to compare the clean source code with the old installation.

```bash
diff -rq \
  ./mantisbt-release-2.6.0 \
  /path/to/old/mantisbt \
  | grep -vE "vendor/|library/|doc/"
```

The command identifies three important types of differences.

### 2.1 Modified Files

Example:

```text
Files official/bug_report_page.php and old/bug_report_page.php differ
```

This means the file exists in both directories, but their contents are different.

Possible reasons include:

- Previous developers added business functionality.
- Existing application behavior was customized.
- Security-related code was modified.
- Unauthorized code was injected.

A difference does not automatically mean malicious code. Every modification must be reviewed.

### 2.2 Files Existing Only in the Old Installation

Example:

```text
Only in old/config: config_inc.php
Only in old: wechatauth.php
Only in old: vendor
```

These files require individual investigation.

Some may be legitimate application-specific files, while others may be unauthorized additions.

Never copy an unfamiliar file into the new installation simply because it existed in the old environment.

### 2.3 Files Existing Only in the Official Release

Example:

```text
Only in official: admin
Only in official: tests
Only in official: .mailmap
```

These differences are not necessarily problems. They may simply represent files that were missing from the old installation.

## 3. Review Individual File Changes

After identifying the differences, inspect each modified file using `diff -u`.

For example:

```bash
diff -u \
  ./mantisbt-release-2.6.0/bug_report_page.php \
  /path/to/old/mantisbt/bug_report_page.php
```

The output uses the following conventions:

- Lines beginning with `-` were removed or changed from the reference version.
- Lines beginning with `+` were added or changed in the old version.

Pay particular attention to newly added PHP code and JavaScript.

Potentially dangerous patterns include:

```php
eval(...);
assert(...);
system(...);
```

Also investigate suspicious uses of:

```php
base64_decode(...);
shell_exec(...);
```

These functions are not inherently malicious, but unexplained execution of decoded content or operating-system commands deserves careful investigation.

Do not rely exclusively on keyword searches. Review the surrounding logic, input sources, execution paths, and file origins.

## 4. Analyze the Actual MantisBT Customizations

During the migration, the following differences were identified:

```text
bug_report_page.php
bug_update_page.php
bug_view_inc.php

config/config_inc.php
config/config_inc.php.bak
config_defaults_inc.php

core/email_api.php
core.php
index.php

wechatauth.php
wechatauth.conf.php

vendor/
.git/
.idea/
```

These files can be divided into several functional groups.

### 4.1 Image Pasting and Rendering

The following three files are particularly important:

| File | Purpose |
|---|---|
| `bug_report_page.php` | Issue creation page |
| `bug_update_page.php` | Issue editing page |
| `bug_view_inc.php` | Issue details and historical content rendering |

The old installation implemented a custom image-pasting mechanism directly in the issue creation page.

It listened for browser clipboard events:

```javascript
document
    .getElementById('description')
    .addEventListener('paste', function(event) {
        var items = event.clipboardData.items;
    });
```

When an image was detected, it used `FileReader` to convert the image into a Base64 data URL.

```javascript
var reader = new FileReader();

reader.onload = function(event) {
    var base64 = event.target.result;

    // Insert the image into the editable description area.
};

reader.readAsDataURL(blob);
```

The implementation also replaced the original textarea with an editable HTML element.

This allowed employees to paste screenshots directly into the Description and Steps to Reproduce fields.

The important detail is that images were stored as HTML containing Base64 data:

```html
<img src="data:image/png;base64,...">
```

This explains why the old application could display screenshots directly inside issue descriptions without using the standard attachment upload mechanism.

However, storing large Base64 images in text fields has several disadvantages:

- Database records become significantly larger.
- Issue pages take longer to load.
- Historical content requires special HTML rendering behavior.
- Security risks increase when HTML content is rendered without proper sanitization.

Therefore, the original implementation should be treated as legacy functionality rather than a recommended design for new development.

### 4.2 Enterprise WeChat Authentication

The following files were also different:

```text
index.php
core.php
wechatauth.php
wechatauth.conf.php
```

These modifications appear to be related to enterprise authentication or WeChat-based login.

If the new installation still requires this functionality, review the authentication flow separately.

Pay particular attention to:

- Authentication verification.
- Session handling.
- Redirect destinations.
- Request parameter validation.
- Access-control enforcement.

Do not migrate the entire old authentication implementation without understanding how it works.

### 4.3 Email Customizations

The following file was modified:

```text
core/email_api.php
```

This may contain custom email notification behavior.

Inspect the differences to determine whether the changes involve:

- Email templates.
- Recipient selection.
- Notification triggers.
- Additional enterprise messaging integrations.

If the customization is still required, consider implementing it through supported plugin hooks rather than modifying the core email API.

### 4.4 Application Configuration

The old installation contained:

```text
config/config_inc.php
config/config_inc.php.bak
config_defaults_inc.php
```

The recommended approach is to keep application-specific settings in the new installation's `config/config_inc.php`.

Do not replace the new official `config_defaults_inc.php` with the old customized version.

Review and migrate only the settings that are still required, such as:

- Database connection information.
- SMTP configuration.
- File upload settings.
- Authentication settings.
- Custom HTTP headers.

Credentials and other secrets should be transferred through a secure process, not copied into source repositories.

## 5. Handle Terminal Output When Using tmux

A full source-code comparison can generate thousands of lines.

When working inside tmux, trying to inspect everything directly in the terminal is inconvenient.

Instead, redirect the output to a file.

For example:

```bash
{
    echo "=== bug_report_page.php ==="
    diff -u \
      ./mantisbt-release-2.6.0/bug_report_page.php \
      /path/to/old/mantisbt/bug_report_page.php

    echo "=== bug_update_page.php ==="
    diff -u \
      ./mantisbt-release-2.6.0/bug_update_page.php \
      /path/to/old/mantisbt/bug_update_page.php

    echo "=== bug_view_inc.php ==="
    diff -u \
      ./mantisbt-release-2.6.0/bug_view_inc.php \
      /path/to/old/mantisbt/bug_view_inc.php
} > /tmp/mantis_image_diff.txt
```

Then inspect the results using `less`:

```bash
less /tmp/mantis_image_diff.txt
```

Useful keyboard shortcuts:

| Key | Action |
|---|---|
| `Space` | Next page |
| `b` | Previous page |
| `/keyword` | Search |
| `n` | Next search result |
| `q` | Exit |

You can also transfer the generated text file to a local computer for easier review.

This is much more practical than repeatedly scrolling through large terminal outputs.

## 6. Preserve Historical Base64 Images

One of the most important migration challenges is preserving historical issue descriptions.

The old database contains HTML fragments similar to:

```html
<img src="data:image/png;base64,...">
```

A clean MantisBT installation may not render these images as expected because of its text-formatting and HTML security policies.

There are two separate concerns:

1. Whether MantisBT allows the stored HTML to be rendered.
2. Whether the browser allows images using the `data:` URL scheme.

These concerns must be addressed independently.

### 6.1 HTML Sanitization

MantisBT uses its formatting mechanism to process issue descriptions and other text fields.

Simply disabling text processing or allowing arbitrary HTML is not a safe solution.

Doing so may introduce stored cross-site scripting (XSS) vulnerabilities, especially when issue descriptions can be submitted by ordinary users.

Instead, review the existing formatting behavior and implement a controlled rendering strategy.

The application should only permit the HTML elements and attributes that are genuinely required.

For example, image rendering may require carefully validated `img` elements and restricted image sources.

Do not blindly disable HTML sanitization across the entire application.

### 6.2 Content Security Policy

If historical images use Base64 data URLs, the browser's Content Security Policy must permit them.

The relevant directive is:

```text
img-src 'self' data:
```

This can be incorporated into an appropriately designed CSP policy.

Avoid replacing the entire existing security policy with an overly permissive configuration.

In particular, enabling `unsafe-eval` or broadly allowing inline scripts just to display historical images is unnecessary and weakens browser-side protection.

Test the policy against the actual scripts, stylesheets, and image sources used by the new installation.

### 6.3 Test Historical Records Before Migration

Before making changes in production, select several existing issues containing:

- Text only.
- One embedded screenshot.
- Multiple embedded screenshots.
- Text mixed with images.
- Large Base64 images.

Verify that the new installation displays them correctly without allowing arbitrary HTML execution.

The original database records should remain unchanged during this process.

## 7. Replace Core Modifications with a Custom Plugin

After reviewing the migration process, another problem became apparent.

Directly modifying files such as:

```text
bug_report_page.php
bug_update_page.php
bug_view_inc.php
```

creates long-term maintenance problems.

Every time MantisBT is upgraded or redeployed, these modifications must be reviewed and applied again.

A custom Git repository containing the entire MantisBT source code is also inconvenient because it makes future upstream updates more complicated.

A better approach is to use the MantisBT plugin architecture.

Instead of modifying official core files, put custom functionality inside an independent plugin.

For the inline image-pasting requirement, a plugin can use MantisBT event hooks to inject JavaScript into the relevant pages.

A possible structure is:

```text
plugins/
└── InlinePaste/
    ├── InlinePaste.php
    ├── files/
    │   └── inline_paste.js
    └── README.md
```

The main plugin file registers the necessary hook:

```php
<?php

class InlinePastePlugin extends MantisPlugin {

    function register() {
        $this->name = 'Inline Paste Image';
        $this->description = 'Paste screenshots into issue descriptions.';
        $this->version = '1.0.0';
        $this->requires = array(
            'MantisCore' => '2.6.0',
        );
    }

    function hooks() {
        return array(
            'EVENT_LAYOUT_BODY_END' => 'inject_paste_script',
        );
    }

    function inject_paste_script() {
        $page = basename($_SERVER['SCRIPT_NAME']);

        if (
            $page !== 'bug_report_page.php' &&
            $page !== 'bug_update_page.php'
        ) {
            return;
        }

        echo '<script src="' .
            plugin_file('inline_paste.js') .
            '"></script>';
    }
}
```

The JavaScript file can then handle the clipboard events and synchronize editor content with the original form fields.

The exact implementation should be tested against MantisBT 2.6.0, especially its form submission behavior and historical HTML handling.

Important security considerations include:

- Do not trust HTML loaded from historical issue descriptions.
- Sanitize existing content before rendering it as editable HTML.
- Avoid inserting untrusted clipboard content through unsafe HTML operations.
- Validate pasted image MIME types and file sizes.
- Preserve the original form field names and submission behavior.
- Avoid unnecessarily weakening the application's CSP.

For a production environment, a more robust implementation would also consider storing new images as standard attachments instead of embedding large Base64 strings in issue descriptions.

If employees must see images directly inside the description, an attachment-backed rich-text editor is a better long-term architecture.

## 8. Why Plugin-Based Development Is Better

A plugin-based architecture provides several advantages over modifying official MantisBT source files.

| Aspect | Core Modification | Custom Plugin |
|---|---|---|
| Upgrade complexity | High | Lower |
| Migration | Manual code merging | Copy plugin directory |
| Source maintenance | Mixed with official code | Independent |
| Feature isolation | Limited | Better |
| Security auditing | Review modified core files | Review plugin separately |
| Reusability | Difficult | Easier |

The main advantage is separation.

The official MantisBT source code can remain untouched, while custom business functionality is maintained independently.

A plugin can also have its own Git repository.

For example:

```text
mantisbt/
├── core/
├── plugins/
│   └── InlinePaste/
│       ├── InlinePaste.php
│       ├── files/
│       └── README.md
└── config/
```

This makes it easier to maintain custom functionality across server migrations and future upgrades.

However, plugins still need compatibility testing whenever the MantisBT version changes.

## 9. Recommended Migration Workflow

Based on this migration, the following workflow provides a practical balance between security and maintainability.

### Step 1: Deploy a Clean Installation

- Download the official MantisBT source.
- Deploy it on the new server.
- Keep the official source files unchanged.

### Step 2: Audit the Old Installation

- Compare the old source against the same official release.
- Generate a complete list of modified and additional files.
- Review all PHP and JavaScript changes.
- Investigate unfamiliar files and directories.
- Never assume that a modified file is legitimate.

### Step 3: Identify Required Business Features

Separate the old modifications into functional categories:

- Inline image pasting.
- Historical image rendering.
- Enterprise authentication.
- Email notifications.
- Application configuration.

Determine which features are still necessary.

### Step 4: Design Independent Implementations

Where possible:

- Replace core modifications with plugins.
- Use standard MantisBT attachment handling.
- Implement controlled historical HTML rendering.
- Keep authentication and notification logic separate.
- Move application-specific settings into the appropriate configuration file.

### Step 5: Validate Historical Data

Test existing issue records before switching production traffic.

Pay particular attention to Base64 images, HTML formatting, and attachment access.

### Step 6: Perform Security Testing

Verify:

- Authentication and authorization.
- File upload restrictions.
- HTML sanitization.
- Content Security Policy.
- Plugin permissions.
- PHP and application logs.

### Step 7: Document and Version Custom Plugins

Keep each custom plugin in its own Git repository.

Document its supported MantisBT versions, installation procedure, configuration, and dependencies.

This allows future deployments to reuse the same customization without manually modifying official source files.

## Conclusion

Migrating a compromised MantisBT installation is not simply a matter of copying the old application directory to a new server.

The real challenge is distinguishing legitimate business customizations from potentially malicious modifications while preserving historical application data.

Comparing the old installation against a clean official release provides a practical starting point for this process.

However, repeatedly modifying official source files creates unnecessary maintenance costs, particularly when future upgrades and server migrations are involved.

A plugin-based architecture offers a cleaner alternative.

By keeping custom functionality independent of the official source code, developers can simplify deployment, improve auditability, and reduce the effort required for future upgrades.

**The key principle is simple: keep the official application clean, isolate custom functionality in plugins, and treat every file from a compromised environment as untrusted until it has been reviewed.**