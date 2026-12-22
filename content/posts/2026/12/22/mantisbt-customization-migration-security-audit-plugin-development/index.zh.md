+++
title = "MantisBT 定制功能迁移：安全审计与插件化开发实践"
slug = "mantisbt-customization-migration-security-audit-plugin-development"
date = 2026-12-22T10:00:00+08:00
lastmod = 2026-12-22T10:00:00+08:00
description = "介绍如何通过官方源码差异对比审计被入侵的旧版 MantisBT 环境，安全迁移业务定制功能，并使用插件替代核心源码修改。"
tags = ["MantisBT", "PHP", "Security", "Plugin Development", "Code Migration"]
categories = ["Development"]
draft = false

toc = true

image = "cover.png"
image_alt = "MantisBT security audit and plugin-based migration from legacy customizations to a cleaner, safer architecture."

+++

# MantisBT 定制功能迁移：安全审计与插件化开发实践

当一个运行多年的 MantisBT 系统需要迁移到新服务器时，真正困难的往往不是重新部署程序，而是如何安全地找回旧系统中积累的业务定制功能。

尤其是在旧服务器已经确认被入侵的情况下，直接复制旧系统的程序文件存在很大的安全风险。攻击者可能已经在原有代码目录中植入 Webshell、恶意脚本或其他持久化后门。

因此，迁移时不能简单地将旧代码覆盖到新部署的官方程序上。更可靠的方式是以官方原版源码为基准，逐项审计差异，只提取经过确认的业务逻辑，然后通过独立插件实现需要保留的功能。

本文以 MantisBT 2.6.0 为例，介绍完整的审计、迁移和插件化开发过程。

## 1. 使用官方源码作为审计基准

首先，需要准备一份干净的官方 MantisBT 2.6.0 源码。

建议使用与新服务器部署版本完全一致的官方发行包，避免版本差异影响审计结果。

例如，将官方源码解压到：

```bash
mkdir -p /tmp/audit
cd /tmp/audit

tar -xzf mantisbt-2.6.0.tar.gz
```

假设：

- `/tmp/audit/mantisbt-2.6.0`：官方纯净版源码。
- `/var/www/mantisbt`：旧服务器上的原有程序目录。

接下来，通过 `diff -rq` 对比两个目录：

```bash
diff -rq /tmp/audit/mantisbt-2.6.0 /var/www/mantisbt \
    | grep -vE "vendor/|library/|doc/"
```

`diff -rq` 可以递归比较两个目录，并列出文件差异，而不需要直接输出所有文件内容。

比较结果主要分为三类：

### 1.1 旧目录中存在、官方目录中不存在的文件

例如：

```text
Only in /var/www/mantisbt: wechtauth.php
Only in /var/www/mantisbt/plugins: CustomPlugin
```

这意味着这些文件并不属于对应版本的官方源码。

它们可能是：

- 公司自行开发的业务功能。
- 第三方插件。
- 历史遗留文件。
- 攻击者上传的恶意脚本或 Webshell。

**不要因为文件存在于旧系统中，就直接将其迁移到新服务器。**

每个文件都必须单独确认来源、用途和代码安全性。

### 1.2 官方文件在新旧目录中存在差异

例如：

```text
Files /tmp/audit/mantisbt-2.6.0/bug_report_page.php
and /var/www/mantisbt/bug_report_page.php differ
```

这意味着官方文件曾经被修改过。

这些修改可能包含：

- 创建问题页面的业务逻辑。
- 编辑问题页面的定制功能。
- 图片粘贴和显示逻辑。
- 企业微信统一认证。
- 邮件通知相关修改。

这类文件是审计和提取历史业务逻辑的重点。

### 1.3 官方目录中存在、旧目录中不存在的文件

这通常意味着旧系统缺少某些官方文件。

可能是历史升级过程中删除的文件，也可能是人为修改或攻击行为造成的。

不要直接根据文件差异判断原因，需要结合版本和实际使用情况进一步确认。

## 2. 使用 diff -u 审计具体代码修改

目录对比只能告诉我们哪些文件存在差异，无法直接判断修改的实际用途。

因此，需要继续使用 `diff -u` 查看具体代码：

```bash
diff -u \
    /tmp/audit/mantisbt-2.6.0/bug_report_page.php \
    /var/www/mantisbt/bug_report_page.php
```

输出中的符号含义：

- `-`：官方原始文件中存在，但旧文件中被删除的代码。
- `+`：旧文件中新增或修改的代码。
- 没有符号的部分：用于展示修改位置的上下文。

例如：

```diff
- echo '<textarea name="description"></textarea>';
+ echo '<div id="description" contenteditable="true"></div>';
```

这段差异说明旧系统可能修改了 Description 输入框的实现方式。

通过逐文件检查，可以逐渐还原历史定制功能。

### 2.1 不要仅凭危险函数名称判断后门

审计时可以重点关注：

```text
eval(
base64_decode(
system(
shell_exec(
assert(
$_POST
$_GET
```

但需要注意，这些关键字本身并不能证明代码就是恶意的。

例如，`base64_decode()` 也可能用于正常的数据处理。

真正需要关注的是：

- 是否存在未经授权的命令执行。
- 是否将用户输入直接传递给危险函数。
- 是否存在隐藏的远程访问入口。
- 是否存在可疑的文件写入或权限修改。
- 是否存在不符合业务逻辑的代码。
- 是否存在混淆、动态执行或隐藏的持久化行为。

对于来源不明的新增文件，应该优先隔离和分析，而不是直接迁移。

## 3. 整理历史定制功能

完成差异审计后，需要将修改过的代码按照业务用途分类。

在 MantisBT 2.6.0 的实际迁移过程中，可以重点检查以下文件：

| 文件或目录 | 审计重点 |
|---|---|
| `bug_report_page.php` | 创建问题页面的定制功能 |
| `bug_update_page.php` | 编辑问题页面的定制功能 |
| `bug_view_inc.php` | 问题详情页面的显示逻辑 |
| `config/config_inc.php` | 系统配置和自定义参数 |
| `config/config_inc.php.bak` | 历史配置备份，不应直接信任 |
| `config_defaults_inc.php` | 默认配置是否被修改 |
| `core/email_api.php` | 邮件发送和通知逻辑 |
| `core.php` | 核心初始化逻辑 |
| `index.php` | 程序入口和认证逻辑 |
| `wechtauth.php` | 企业微信统一认证 |
| `wechtauth.conf.php` | 企业微信认证配置 |

这些文件并不意味着全部都需要迁移。

正确的处理方式是：

1. 确认修改是否属于实际业务需求。
2. 找出对应的业务逻辑。
3. 检查是否存在安全隐患。
4. 判断是否可以通过官方配置或插件实现。
5. 只迁移经过确认的功能。

对于 `vendor/`、`.git/`、`.idea/` 等目录，也应结合实际用途单独处理，不能简单地将整个旧目录复制到新环境。

## 4. 迁移 Base64 图片粘贴功能

本次迁移中，一个比较典型的定制需求是：

**在创建问题和编辑问题时，可以直接通过 Ctrl+V 粘贴截图。**

旧系统修改了 MantisBT 的 Description 和 Steps to Reproduce 输入框，使其支持图片粘贴。

基本实现流程如下：

1. 监听输入框的剪贴板粘贴事件。
2. 判断剪贴板内容是否包含图片。
3. 通过 `FileReader` 读取图片。
4. 将图片转换为 Base64 Data URL。
5. 将图片插入编辑区域。
6. 将编辑区域的 HTML 同步到原始表单字段。
7. 提交问题时，将图片数据一并保存。

例如：

```javascript
$div[0].addEventListener('paste', function(event) {
    var items = (event.clipboardData || event.originalEvent.clipboardData).items;

    for (var i = 0; i < items.length; i++) {
        if (items[i].type.indexOf('image') !== -1) {
            event.preventDefault();

            var blob = items[i].getAsFile();
            var reader = new FileReader();

            reader.onload = function(e) {
                $div.append(
                    '<img src="' + e.target.result + '" style="max-width:100%;">'
                );

                $ta.val($div.html());
            };

            reader.readAsDataURL(blob);
        }
    }
});
```

最终，图片可能以如下形式保存在问题描述的 HTML 内容中：

```html
<img src="data:image/png;base64,..." />
```

这种方式实现起来比较直接，也可以让历史问题数据继续保留图片内容。

但是，它也带来了两个需要单独处理的问题：

- MantisBT 对 HTML 内容的处理和过滤。
- 浏览器内容安全策略（CSP）对 Data URL 图片的限制。

### 4.1 HTML 内容过滤与 CSP 是两个不同的问题

HTML 内容过滤决定了保存的 HTML 标签是否会被处理或转义。

CSP 则决定浏览器是否允许加载特定来源的资源。

例如，页面中的图片使用：

```html
<img src="data:image/png;base64,..." />
```

如果 CSP 的 `img-src` 没有允许 `data:`，浏览器就可能阻止图片显示。

因此，不能将 HTML 过滤问题和 CSP 问题混为一谈。

在处理历史 Base64 图片时，应当：

- 明确哪些 HTML 标签和属性是业务需要的。
- 对图片标签进行严格白名单验证。
- 限制允许的图片 MIME 类型。
- 检查图片数据和文件大小。
- 避免允许任意 HTML 或脚本执行。
- 根据实际需求配置最小范围的 CSP 权限。

尤其需要注意，不应该为了让图片显示而全局关闭所有 HTML 安全过滤，也不应该通过添加 `unsafe-eval` 等方式放宽脚本执行策略。

如果继续使用 Base64 图片，还需要考虑数据库体积和页面加载性能。对于图片数量较多或文件较大的系统，独立附件存储通常是更合适的长期方案。

## 5. 使用 MantisBT 插件替代核心源码修改

经过审计后，可以确认图片粘贴功能属于需要保留的业务功能。

但是，不建议继续修改：

```text
bug_report_page.php
bug_update_page.php
core/string_api.php
```

这些文件属于 MantisBT 官方程序的一部分。

直接修改核心源码会带来几个问题：

- 后续升级时容易覆盖定制代码。
- 官方版本更新后需要重新合并修改。
- 很难区分官方代码和自定义代码。
- 一旦迁移或部署新的环境，就需要重新检查这些修改。

更合理的方式是将图片粘贴功能独立实现为插件。

例如：

```text
plugins/
└── InlinePaste/
    ├── InlinePaste.php
    ├── README.md
    └── files/
        └── inline_paste.js
```

插件负责注册事件，并在需要的页面加载独立 JavaScript 文件。

### 5.1 插件注册

MantisBT 2.6.0 的插件实现需要显式加载插件基类：

```php
<?php

require_once(
    config_get('class_path') . 'MantisPlugin.class.php'
);

class InlinePastePlugin extends MantisPlugin {

    function register() {
        $this->name = 'Inline Paste Image';
        $this->description = 'Paste screenshots into issue fields';
        $this->version = '1.0.0';

        $this->requires = array(
            'MantisCore' => '2.0.0'
        );
    }

    function hooks() {
        return array(
            'EVENT_LAYOUT_BODY_END' => 'inject_paste_script',
        );
    }

    function inject_paste_script() {
        $t_page = basename($_SERVER['SCRIPT_NAME']);

        if (
            $t_page !== 'bug_report_page.php' &&
            $t_page !== 'bug_update_page.php'
        ) {
            return;
        }

        echo '<script type="text/javascript" src="' .
            plugin_file('inline_paste.js') .
            '"></script>';
    }
}
```

这里使用 `EVENT_LAYOUT_BODY_END` 事件，在页面布局结束时加载插件脚本。

同时，通过判断当前页面，只在创建问题和编辑问题页面加载相关功能。

### 5.2 将 JavaScript 放在独立文件中

JavaScript 代码放在：

```text
plugins/InlinePaste/files/inline_paste.js
```

通过外部脚本文件加载，而不是直接在 PHP 中输出大量内联 JavaScript。

这种方式也更容易兼容 CSP 中的：

```text
script-src 'self'
```

因为浏览器加载的是当前站点自身的外部 JavaScript 文件，不需要为了运行插件而开放任意内联脚本。

需要注意，以上代码展示的是插件结构和事件加载方式。实际部署时，仍然需要针对 MantisBT 2.6.0 验证事件、资源路径和表单字段兼容性。

另外，编辑区域的 HTML 处理必须经过严格验证，不能直接将不可信的用户内容作为安全 HTML 插入页面。

### 5.3 安装插件

将插件放入 MantisBT 的 `plugins` 目录：

```bash
cd /path/to/mantisbt/plugins

git clone <your-repository-url> InlinePaste
```

然后登录 MantisBT 管理后台：

1. 进入 **Manage**。
2. 打开 **Manage Plugins**。
3. 在 Available Plugins 中找到 Inline Paste Image。
4. 点击 Install。
5. 安装完成后，检查插件是否正常加载。

如果插件没有出现在列表中，需要检查插件目录结构、PHP 文件语法和基类加载方式。

对于 PHP OPcache 环境，还需要确认文件变更是否已经被 PHP 进程识别。

## 6. 迁移过程中的其他注意事项

### 6.1 企业微信统一认证

如果旧系统使用了企业微信统一认证，例如：

```text
wechtauth.php
wechtauth.conf.php
```

不要直接复制旧文件。

应当重新检查：

- 认证流程。
- 回调地址。
- 用户身份映射。
- 应用凭据。
- Token 和签名校验。
- 登录状态管理。

尤其是配置文件中可能包含应用 Secret 等敏感信息，应在新环境中重新配置凭据，而不是继续使用来源不明的旧配置。

### 6.2 邮件通知功能

如果旧系统修改过：

```text
core/email_api.php
```

需要确认修改是否属于业务需求。

如果只是修改 SMTP 地址、发件人名称或邮件参数，应优先使用 MantisBT 官方配置项，而不是保留对邮件核心代码的修改。

如果确实存在特殊业务逻辑，再考虑通过插件或独立扩展实现。

### 6.3 配置文件迁移

`config/config_inc.php` 通常包含数据库连接、邮件配置和系统定制参数。

它不应该与官方源码一起直接复制。

建议重新创建配置文件，只提取经过确认的配置项，并重新生成数据库凭据、认证密钥和其他敏感信息。

## 7. 使用 tmux 保存和查看审计结果

当旧系统文件较多时，直接在终端输出完整的 diff 结果并不方便。

可以将对比结果保存到文件：

```bash
diff -u official.php old.php > changes.diff
```

然后使用：

```bash
less changes.diff
```

常用快捷键：

| 按键 | 作用 |
|---|---|
| `Space` | 向下翻页 |
| `b` | 向上翻页 |
| `/keyword` | 搜索关键词 |
| `n` | 查找下一个匹配项 |
| `q` | 退出 |

如果需要在 SSH 会话中长时间进行审计，可以使用 tmux：

```bash
tmux new -s mantis-audit
```

这样即使 SSH 连接断开，也可以重新连接到之前的审计会话：

```bash
tmux attach -t mantis-audit
```

对于包含大量文件差异的迁移项目，这种方式会更加方便。

## 8. 推荐的安全迁移流程

综合整个过程，建议按照以下顺序迁移旧版 MantisBT 系统：

1. 准备与新环境版本一致的官方纯净源码。
2. 对旧系统和官方源码进行全量目录对比。
3. 找出所有新增、修改和缺失的文件。
4. 对修改过的官方文件进行逐行审计。
5. 将历史定制功能按照业务用途分类。
6. 隔离来源不明的文件，排除恶意代码。
7. 重新创建配置文件，不直接复制旧环境敏感配置。
8. 将需要保留的业务功能迁移到插件或独立扩展。
9. 检查历史数据兼容性，特别是 Base64 图片和 HTML 内容。
10. 在新环境中逐项验证功能，确认没有遗留旧系统的安全风险。

## Conclusion

对于已经被入侵的旧系统，迁移的重点不是尽可能完整地复制原有文件，而是尽可能准确地恢复经过确认的业务功能。

使用官方纯净源码作为对照基准，可以帮助我们识别历史代码修改，并将业务定制与潜在恶意代码区分开来。

而通过 MantisBT 插件机制实现定制功能，则可以减少对官方核心源码的修改，让后续升级和维护更加简单。

**保持官方核心代码干净，将业务定制独立插件化，并且只迁移经过审计的代码，是这次 MantisBT 迁移过程中最重要的经验。**