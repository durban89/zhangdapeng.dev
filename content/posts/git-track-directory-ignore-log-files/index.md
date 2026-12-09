+++
title = "How to Track a Directory While Ignoring Its Log Files in Git"
slug = "git-track-directory-ignore-log-files"
date = "2026-12-08T14:00:00+08:00"
lastmod = "2026-12-08T14:00:00+08:00"
description = "Learn how to track a directory such as Laravel storage/logs in Git while ignoring its log files using .gitignore negation rules."
categories = ["Git", "Development"]
tags = ["Git", ".gitignore", "Git Tips", "Laravel"]

toc = true

image = "cover.png"
image_alt = "Git tutorial showing how to track the storage/logs directory with .gitkeep while ignoring log files using .gitignore negation rules."
+++

## Introduction

When working with a Laravel project, you may want to include the `storage/logs` directory in your Git repository while keeping generated log files out of version control.

A common approach is to use `.gitignore` negation rules (`!`) to exclude specific files from an otherwise ignored directory.

However, Git has an important behavior that can make this approach confusing: **Git does not recursively scan directories that are already ignored.**

This article explains how to configure `.gitignore` correctly and why simply adding an exception rule may not work.

## 1. The Initial Problem

Suppose your project's `.gitignore` contains:

```gitignore
/storage/*
```

This rule ignores everything directly under the `storage` directory, including:

```text
storage/
├── app/
├── framework/
└── logs/
    ├── laravel.log
    └── .gitkeep
```

If you try to add the directory:

```bash
git add storage/logs
```

Git may display a message similar to:

```text
The following paths are ignored by one of your .gitignore files:
storage/logs
hint: Use -f if you really want to add them.
```

The problem is that the parent-level ignore rule prevents Git from traversing the `storage` directory.

## 2. Why the Negation Rule Does Not Work

You might initially try this configuration:

```gitignore
/storage/*
!storage/logs/.gitkeep
```

And create a placeholder file:

```bash
touch storage/logs/.gitkeep
```

Unfortunately, this is not sufficient.

The reason is that Git does not examine files inside an ignored directory when its parent directory is excluded.

In other words, even though `!storage/logs/.gitkeep` attempts to explicitly allow the placeholder file, Git cannot reach that file because `storage/logs` is already ignored by the parent rule.

This is an important detail of Git's `.gitignore` behavior.

**To re-include a file, you must first re-include every ignored parent directory in its path.**

## 3. The Correct .gitignore Configuration

The solution is to explicitly allow the `logs` directory before ignoring its contents.

Replace the original `/storage/*` rule with:

```gitignore
# Ignore everything inside storage
/storage/*

# Allow the logs directory
!/storage/logs

# Ignore everything inside logs
/storage/logs/*

# Allow the placeholder file
!/storage/logs/.gitkeep
```

This configuration works as follows:

1. `/storage/*` ignores everything inside `storage`.
2. `!/storage/logs` re-includes the `logs` directory.
3. `/storage/logs/*` ignores all files and subdirectories inside `logs`.
4. `!/storage/logs/.gitkeep` explicitly allows the placeholder file.

The resulting directory structure can look like this:

```text
storage/
├── app/                 # Ignored
├── framework/           # Ignored
└── logs/                # Directory tracked through its contents
    ├── .gitkeep         # Tracked
    ├── laravel.log      # Ignored
    └── application.log  # Ignored
```

## 4. Create the Placeholder File

Git does not track empty directories.

To preserve the `storage/logs` directory structure in the repository, create a placeholder file:

```bash
touch storage/logs/.gitkeep
```

The `.gitkeep` filename is a common convention. It has no special meaning to Git; it is simply an ordinary file used to keep an otherwise empty directory in the repository.

## 5. Add the Directory to Git

After updating `.gitignore` and creating the placeholder file, run:

```bash
git add .gitignore storage/logs/.gitkeep
```

Then check the repository status:

```bash
git status
```

You should see something similar to:

```text
Changes to be committed:

    new file:   .gitignore
    new file:   storage/logs/.gitkeep
```

The actual log files remain ignored.

## 6. Debug .gitignore Rules

When Git does not behave as expected, use `git check-ignore -v` to identify which rule is responsible.

For example:

```bash
git check-ignore -v storage/logs/.gitkeep
```

If the file is ignored, Git prints the matching `.gitignore` file, line number, and rule.

For example:

```text
.gitignore:15:/storage/* storage/logs/.gitkeep
```

If the file is successfully excluded from ignore rules, the command produces no output.

You can also inspect an ignored log file:

```bash
git check-ignore -v storage/logs/laravel.log
```

This is useful for confirming that the placeholder file is allowed while generated logs remain excluded.

## Conclusion

Tracking a directory while ignoring its contents is a common requirement in Laravel and other projects.

The key is understanding how Git handles ignored parent directories and negation rules.

Remember these three principles:

- Git does not track empty directories.
- A negation rule cannot re-include a file if its parent directory remains ignored.
- Every ignored parent directory must be explicitly re-included before Git can track a file inside it.

With the correct `.gitignore` configuration and a `.gitkeep` placeholder, you can preserve `storage/logs` in your repository without committing generated log files.