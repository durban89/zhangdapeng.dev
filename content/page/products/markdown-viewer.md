+++
title = "Markdown Viewer"
description = "A lightweight browser extension that captures Markdown content from webpages and displays it with customizable themes, syntax highlighting, and adjustable font sizes."
date = "2026-12-09T10:00:00+08:00"
lastmod = "2026-12-09T10:00:00+08:00"

layout = "product"

slug = "products/markdown-viewer"
url = "/products/markdown-viewer/"

product_name = "Markdown Viewer"
product_icon = "📝"
product_status = "Available"

github = "https://github.com/durban89/markdown-viewer"

features = [
    "Capture Markdown from the current webpage",
    "Automatic Content-Type detection",
    "Markdown rendering with GitHub Flavored Markdown",
    "Source code and rendered view switching",
    "Multiple built-in Markdown themes",
    "GitHub light and dark themes",
    "Vue and One Dark themes",
    "Automatic system theme detection",
    "Syntax highlighting for code blocks",
    "Adjustable font sizes",
    "One-click Markdown copying",
    "Support for authenticated webpage requests",
    "Chrome and Firefox build support",
    "Lightweight browser extension"
]
+++

Markdown Viewer is a lightweight browser extension that makes it easy to capture, read, and preview Markdown content directly from webpages.

When you open the extension on a webpage, it automatically retrieves the current page content, detects its response type, and determines how to display it.

For Markdown documents, it provides a clean reading experience with customizable themes, syntax highlighting, and adjustable font sizes.

Whether you are reading technical documentation, GitHub README files, or online Markdown documents, Markdown Viewer makes accessing Markdown content more convenient.

---

## Built for reading Markdown on the web

Markdown is widely used for technical documentation, project README files, developer notes, and open-source documentation.

However, Markdown files are not always displayed in a reader-friendly format.

Depending on the server configuration, a `.md` file may be returned as plain text or with a Markdown-specific Content-Type.

Markdown Viewer simplifies this experience by capturing the current webpage and identifying its content type automatically.

Instead of manually downloading Markdown files or opening them in an editor, you can use the browser extension to preview their contents directly.

---

## Core features

**Automatic Markdown detection**

Markdown Viewer inspects the response headers of the current webpage to determine how its content should be displayed.

It recognizes common Markdown Content-Type values, including:

- `text/markdown`
- `text/x-markdown`
- `application/markdown`

It also recognizes URLs ending in `.md`, even when the server returns `text/plain`, `application/octet-stream`, or an empty Content-Type.

**GitHub Flavored Markdown support**

Markdown content is rendered using React Markdown and remark-gfm.

Supported formatting includes:

- Headings and paragraphs
- Tables
- Task lists
- Strikethrough
- Links and images
- Blockquotes
- Inline code and code blocks

This makes it particularly useful for reading technical documentation and project README files.

**Multiple Markdown themes**

Choose the appearance that best fits your reading preferences.

Markdown Viewer includes several built-in themes:

- GitHub Auto
- GitHub Light
- GitHub Dark
- Vue
- One Dark

The GitHub Auto theme automatically follows your system's light or dark appearance preference.

Your selected theme is remembered for future sessions.

**Syntax highlighting**

Code blocks are highlighted using rehype-highlight.

This makes programming examples and technical documentation easier to read across supported programming languages.

**Adjustable font sizes**

Control the reading experience with six font-size levels ranging from 11px to 16px.

Use the A− and A+ controls to adjust text size.

The font-size setting applies proportionally to headings, paragraphs, code blocks, tables, and inline code.

You can also click the displayed font size to restore the default 13px setting.

**Rendered and source views**

Switch between two viewing modes:

- Rendered view: Read Markdown with formatting and syntax highlighting.
- Source view: Inspect the original Markdown text.

This is useful when you want to understand both the final document and its underlying Markdown syntax.

**One-click Markdown copying**

Copy the captured Markdown content with a single click.

This makes it easy to reuse documentation, code examples, and technical notes in your own projects.

**Support for authenticated pages**

Markdown Viewer re-requests the current page using the browser's existing session credentials.

This allows it to retrieve content from pages that require an existing login session, provided the browser request has the necessary access.

---

## How it works

Markdown Viewer uses the current browser tab URL to retrieve and inspect webpage content.

The workflow is intentionally straightforward.

### 1. Capture the current webpage

When you click the extension icon, it retrieves the URL of the active browser tab.

It then sends a request to that URL using the browser's fetch capabilities and includes existing session credentials.

### 2. Detect the response type

The extension examines the response Content-Type header and determines how the content should be handled.

| Response type | Behavior |
| --- | --- |
| Markdown Content-Type | Parse and render Markdown |
| `.md` URL with plain text or binary Content-Type | Parse and render Markdown |
| Other text content | Display as plain text |
| JSON | Display as plain text |
| HTML | Show an HTML page notice |
| Other binary content | Show an unsupported content notice |

### 3. Render Markdown content

When Markdown is detected, the extension processes the content using React Markdown and remark-gfm.

Code blocks are enhanced with syntax highlighting.

The result is displayed in the extension popup.

### 4. Customize your reading experience

You can switch themes, adjust font sizes, inspect the original Markdown source, or copy the captured content.

Your reading preferences make the experience easier to adapt to different documentation styles.

---

## Designed for developers

Markdown Viewer is particularly useful for people who regularly work with Markdown documents.

Typical use cases include:

- Reading GitHub README files
- Previewing raw Markdown documents
- Browsing technical documentation
- Reviewing Markdown-based project notes
- Reading open-source documentation
- Inspecting Markdown formatting and syntax
- Copying documentation snippets for development work

It provides a convenient way to read Markdown without switching between your browser and a separate editor.

---

## Privacy and permissions

Markdown Viewer retrieves content directly from the URL of the current browser tab.

It does not require a separate content-processing backend for its core functionality.

The extension uses browser permissions to access the active tab and request its content.

Important permissions include:

- `tabs`: Read the active browser tab URL.
- `host_permissions`: Allow requests to webpage URLs so the extension can inspect actual response headers and retrieve content using existing session credentials.
- `storage`: Reserved for future use in the current version.

Because the extension requests webpage content with the browser's existing credentials, its host permissions are broad. Users should understand this access requirement before installing the extension.

---

## Technology stack

Markdown Viewer is built with modern frontend and browser extension technologies:

- WXT
- Manifest V3
- React 19
- TypeScript
- Vite
- Tailwind CSS v4
- React Markdown
- remark-gfm
- rehype-highlight

The project uses a modular structure to separate webpage capture, Markdown rendering, theme management, and font-size settings.

---

## Chrome and Firefox support

The project uses WXT to support browser extension builds.

For Chrome, the extension can be built using:

`pnpm build`

For Firefox, use:

`pnpm build:firefox`

The generated extension files can be loaded manually through the browser's extension management page.

---

## Known limitations

Markdown Viewer focuses on capturing content returned directly by webpage requests.

There are some limitations to this approach:

- Client-side rendered (CSR) applications may return only an HTML shell instead of their fully rendered content.
- Content generated dynamically by webpage JavaScript may not be included.
- HTML pages are currently identified but not converted into Markdown.
- Restricted browser pages and extension store pages cannot be captured.

These limitations are important when working with modern web applications that generate their content entirely in the browser.

---

## Open source

Markdown Viewer is independently developed, and its source code is available on GitHub.

**[View Markdown Viewer on GitHub](https://github.com/durban89/markdown-viewer)**

You can explore the implementation, review how webpage capture works, or contribute improvements.

---

## A simpler way to read Markdown

Markdown Viewer is one of my independent developer projects focused on building practical browser tools.

The idea is simple:

> Make Markdown documentation easier to access and read, without leaving your browser.