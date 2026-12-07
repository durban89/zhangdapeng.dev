+++
title = "Automate WXT Chrome Extension Releases with GitHub Actions"
slug = "automate-wxt-chrome-extension-releases-github-actions"
date = 2026-12-07T13:48:00+08:00
lastmod = 2026-12-07T13:48:00+08:00
description = "Learn how to automate WXT Chrome extension builds, version detection, Git tagging, ZIP packaging, and GitHub Releases with GitHub Actions."
categories = ["Development"]
tags = ["GitHub Actions", "WXT", "Chrome Extension", "CI/CD", "Automation"]
draft = false

toc = true

image = "cover.png"
image_alt = "Automating WXT Chrome extension builds and releases with GitHub Actions, including version detection, Git tagging, ZIP packaging, and GitHub Releases."

+++

Maintaining a Chrome extension involves more than writing code. Every new version needs to be built, packaged, and distributed so users can download and install it.

Instead of performing these steps manually, you can use **GitHub Actions** to automate the entire release process.

In this guide, we will configure a workflow that monitors the `main` branch, detects version changes in `package.json`, builds a WXT Chrome extension, creates a Git tag, packages the extension into a ZIP file, and publishes a GitHub Release.

## 1. Project Requirements

This guide assumes your Chrome extension uses the [WXT framework](https://wxt.dev/).

A typical project structure looks like this:

```text
my-extension/
├── .github/
│   └── workflows/
│       └── auto-release.yml
├── entrypoints/
├── public/
├── package.json
├── pnpm-lock.yaml
├── wxt.config.ts
└── ...
```

Make sure your `package.json` contains a version field:

```json
{
  "name": "my-extension",
  "version": "1.0.0",
  "scripts": {
    "build": "wxt build",
    "zip": "wxt zip"
  }
}
```

The version in `package.json` will be used to determine whether a new release is required.

## 2. Create the GitHub Actions Workflow

Create the following file:

```text
.github/workflows/auto-release.yml
```

Add this configuration:

```yaml
name: Auto Tag, Build and Release

on:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  auto-release:
    runs-on: ubuntu-latest

    steps:
      # 1. Checkout repository and fetch all tags
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # 2. Check whether the version has already been released
      - name: Check version
        id: check_version
        run: |
          VERSION=$(node -p "require('./package.json').version")
          TAG="v$VERSION"

          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"

          if git ls-remote --exit-code --tags origin "refs/tags/$TAG" > /dev/null 2>&1; then
            echo "Tag $TAG already exists. Skipping release."
            echo "is_new=false" >> "$GITHUB_OUTPUT"
          else
            echo "New version detected: $TAG"
            echo "is_new=true" >> "$GITHUB_OUTPUT"
          fi

      # 3. Set up pnpm
      - name: Setup pnpm
        if: steps.check_version.outputs.is_new == 'true'
        uses: pnpm/action-setup@v4
        with:
          version: 9

      # 4. Set up Node.js
      - name: Setup Node.js
        if: steps.check_version.outputs.is_new == 'true'
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      # 5. Install dependencies
      - name: Install dependencies
        if: steps.check_version.outputs.is_new == 'true'
        run: pnpm install --frozen-lockfile

      # 6. Build and package the Chrome extension
      - name: Build and Zip extension
        if: steps.check_version.outputs.is_new == 'true'
        run: pnpm wxt zip

      # 7. Create GitHub Release
      - name: Create GitHub Release
        if: steps.check_version.outputs.is_new == 'true'
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.check_version.outputs.tag }}
          name: Release ${{ steps.check_version.outputs.tag }}
          files: .output/*-chrome.zip
          generate_release_notes: true
```

## 3. How the Workflow Works

The workflow consists of several steps.

### Step 1: Monitor the Main Branch

```yaml
on:
  push:
    branches:
      - main
```

GitHub Actions automatically runs whenever new commits are pushed to the `main` branch.

### Step 2: Detect Version Changes

The workflow reads the version from `package.json`:

```bash
VERSION=$(node -p "require('./package.json').version")
TAG="v$VERSION"
```

For example:

```json
{
  "version": "1.0.1"
}
```

The resulting Git tag will be:

```text
v1.0.1
```

Before creating a release, the workflow checks whether the tag already exists on the remote repository.

If the tag exists, the release process is skipped.

If the tag does not exist, the workflow continues with the build and release steps.

This prevents unnecessary releases when you push ordinary code changes without updating the version number.

### Step 3: Build the Chrome Extension

WXT provides a built-in ZIP command:

```bash
pnpm wxt zip
```

This command builds the extension and generates a ZIP archive.

For the default Chrome Manifest V3 build, WXT uses the following output directory:

```text
.output/
```

The generated ZIP file typically follows this naming pattern:

```text
.output/<project-name>-<version>-chrome.zip
```

Using WXT's built-in ZIP command avoids manually navigating into the build directory and creating an archive.

### Step 4: Create a GitHub Release

The workflow uses:

```yaml
uses: softprops/action-gh-release@v2
```

It automatically creates a GitHub Release with the detected version tag.

The ZIP archive is uploaded as a release asset.

The option:

```yaml
generate_release_notes: true
```

enables automatically generated release notes based on the repository's commit history.

## 4. Configure GitHub Workflow Permissions

The workflow needs permission to create Git tags and GitHub Releases.

Go to:

```text
GitHub Repository
  → Settings
  → Actions
  → General
  → Workflow permissions
```

Select:

```text
Read and write permissions
```

The workflow also declares:

```yaml
permissions:
  contents: write
```

This grants the `GITHUB_TOKEN` the repository content permissions required for release operations.

## 5. How to Trigger a New Release

Once the workflow is configured, you only need to update the version in `package.json` and push your changes to `main`.

For example, update:

```json
{
  "version": "1.0.1"
}
```

Then commit and push:

```bash
git add package.json
git commit -m "chore: release v1.0.1"
git push origin main
```

GitHub Actions will automatically:

1. Detect the new version.
2. Check whether the corresponding Git tag exists.
3. Install dependencies.
4. Build the Chrome extension.
5. Generate a ZIP archive.
6. Create the Git tag and GitHub Release.
7. Upload the ZIP archive to the Release.

No manual tagging or packaging is necessary.

## 6. Download and Install the Extension

After the workflow completes successfully, open the repository's GitHub Releases page.

Download the ZIP archive attached to the latest release.

Users can then:

1. Extract the ZIP archive.
2. Open `chrome://extensions/` in Chrome.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the extracted extension directory.

The extracted directory should directly contain `manifest.json`, rather than having another unnecessary nested directory.

This allows users to install the extension without manually building the source code.

## 7. Important Considerations

### Keep the Version Number Consistent

Use `package.json` as the single source of truth for your release version.

WXT can use the package version when generating the extension manifest, so you generally do not need to maintain separate version numbers manually.

### Avoid Reusing Existing Tags

Git tags should be unique and should not be reused for different releases.

For example:

```text
v1.0.0
v1.0.1
v1.0.2
```

If the version remains unchanged, the workflow skips the release process.

### Verify the Generated ZIP File

If the release step cannot find the ZIP archive, inspect the `.output` directory:

```bash
ls -lah .output/
```

Confirm the actual generated filename and adjust the workflow's `files` pattern if necessary.

### Use a Lockfile

For reproducible builds, commit your `pnpm-lock.yaml` file and use:

```bash
pnpm install --frozen-lockfile
```

This ensures that GitHub Actions installs dependencies according to the committed lockfile.

## Conclusion

GitHub Actions makes it straightforward to automate Chrome extension releases.

By combining WXT's built-in ZIP command with GitHub Actions, you can build a simple CI/CD pipeline that detects version changes, packages the extension, creates Git tags, and publishes downloadable GitHub Releases.

The resulting workflow reduces repetitive release tasks and provides users with a convenient way to download and install the latest version of your Chrome extension.