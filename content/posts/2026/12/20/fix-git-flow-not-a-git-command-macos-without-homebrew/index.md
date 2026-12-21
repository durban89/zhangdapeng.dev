+++
title = "Fixing the 'git: flow is not a git command' Error on macOS Without Homebrew"
slug = "fix-git-flow-not-a-git-command-macos-without-homebrew"
date = 2026-12-20T10:00:00+08:00
lastmod = 2026-12-20T10:00:00+08:00
description = "Learn how to install Git Flow AVH Edition on macOS without Homebrew, including manual installation, Gitee mirror considerations, and troubleshooting."
tags = ["Git", "Git Flow", "macOS", "Gitee", "Developer Tools"]
categories = ["Development"]

toc = true

image = "cover.png"
image_alt = "Git Flow installation on macOS without Homebrew, featuring terminal commands and Git branching workflow"
+++

# Fixing the 'git: flow is not a git command' Error on macOS Without Homebrew

When running a Git Flow command, you may encounter the following error:

```bash
git: 'flow' is not a git command. See 'git --help'.
```

This error usually means that Git Flow is not installed or that Git cannot locate its executable files.

Git Flow is not part of standard Git. It is an extension that provides a collection of commands for managing Git branches based on Vincent Driessen's branching model.

If you use macOS but prefer not to install Homebrew, you can install Git Flow manually from its source code without relying on a package manager.

This article explains how to install Git Flow AVH Edition on macOS, use alternative Git repository mirrors, and verify the installation.

## 1. What Is Git Flow?

Git Flow is a branching workflow that introduces a structured approach to managing software development.

It provides commands for common development tasks, including:

- `feature`: Manage feature development branches.
- `bugfix`: Manage bug-fix branches.
- `release`: Prepare release branches.
- `hotfix`: Handle urgent production fixes.
- `support`: Maintain older versions.

For example:

```bash
git flow feature start user-authentication
```

This command creates a feature branch using the Git Flow branching conventions.

Git Flow is implemented as a collection of Git extension scripts rather than being included in the standard Git executable.

Therefore, installing Git alone does not necessarily provide the `git flow` command.

## 2. Install Git Flow on macOS Without Homebrew

Homebrew is a popular package manager for macOS, but it is not required to install Git Flow.

If you prefer a lightweight installation without additional package management dependencies, you can clone the source repository and install it manually.

### Step 1: Install Xcode Command Line Tools

Git Flow uses standard development utilities such as `make`.

First, check whether these tools are available:

```bash
git --version
make --version
```

If `make` is unavailable, install Apple's Command Line Tools:

```bash
xcode-select --install
```

This provides the basic development utilities required for building and installing software.

### Step 2: Clone the Git Flow AVH Repository

The recommended source is the Git Flow AVH Edition repository:

https://github.com/petervanderdoes/gitflow-avh

Clone it using Git:

```bash
git clone https://github.com/petervanderdoes/gitflow-avh.git
```

Enter the project directory:

```bash
cd gitflow-avh
```

The AVH Edition includes the `gitflow-shFlags` dependency directly in the repository, so a recursive submodule clone is not required for this version.

### Step 3: Install Git Flow

Build and install Git Flow:

```bash
make
sudo make install
```

The installation script copies the required Git Flow commands into the configured installation directory.

If you prefer installing it into a user-controlled directory rather than a system directory, check the Makefile's supported installation prefix and configure it accordingly.

For example, if the Makefile supports the `prefix` variable:

```bash
make
make prefix="$HOME/.local" install
```

Make sure the installation directory is included in your shell's PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

You can add this line to `~/.zshrc` to make the change persistent.

### Step 4: Verify the Installation

Open a new terminal window and execute:

```bash
git flow version
```

If the installation succeeds, Git Flow should display its version information.

You can also check the available commands:

```bash
git flow help
```

## 3. Using Gitee Mirrors Instead of GitHub

If GitHub is slow or inaccessible from your network, you may prefer downloading the source code through a Gitee mirror.

Gitee hosts many GitHub project mirrors maintained by individual developers and organizations.

However, not every repository on Gitee is an official or regularly synchronized mirror.

### Step 1: Search for a Git Flow AVH Mirror

Open Gitee:

https://gitee.com/

Search for:

```text
gitflow-avh
```

Check the repository information before cloning it.

Ideally, verify:

- Whether the repository is a mirror of `[petervanderdoes/gitflow-avh](https://gitee.com/trusted-list/gitflow-avh.git)`.
- Whether it contains the expected Git Flow scripts.
- Whether its latest available version is compatible with your environment.
- Whether the repository contains the `gitflow-shFlags` file.

### Step 2: Clone the Gitee Repository

After finding a suitable mirror, copy its HTTPS clone URL.

For example:

```bash
git clone https://gitee.com/trusted-list/gitflow-avh.git
```

Replace the example URL with the actual repository URL.

Then enter the directory:

```bash
cd gitflow-avh
```

### Step 3: Check the Required Files

Before installing, verify that the repository contains the expected files:

```bash
ls
```

In particular, check for:

```text
git-flow
git-flow-feature
git-flow-release
git-flow-hotfix
git-flow-init
gitflow-common
gitflow-shFlags
Makefile
```

The AVH Edition removed the external `shFlags` submodule dependency and includes the required script directly in the repository.

If `gitflow-shFlags` is missing, the mirror may be incomplete or based on an older source version.

Avoid copying arbitrary dependency files into the project without verifying their source and compatibility.

### Step 4: Install from the Mirror

Once the source files have been verified, run:

```bash
make
sudo make install
```

Then verify:

```bash
git flow version
```

## 4. Alternative: Install Git Flow Using MacPorts

If you prefer using a package manager but do not want Homebrew, MacPorts is another option.

After installing MacPorts, execute:

```bash
sudo port install git-flow
```

This provides an alternative to manually cloning and installing the source code.

However, if you prefer not to use any package manager, the manual installation method described earlier is sufficient.

## 5. Initialize Git Flow in Your Project

After installing Git Flow, navigate to your Git repository:

```bash
cd /path/to/your/project
```

Initialize Git Flow:

```bash
git flow init
```

Git Flow will ask you to configure the branch names and prefixes.

Typical defaults include:

| Setting | Default |
|---|---|
| Production branch | main or master |
| Development branch | develop |
| Feature prefix | feature/ |
| Bugfix prefix | bugfix/ |
| Release prefix | release/ |
| Hotfix prefix | hotfix/ |
| Support prefix | support/ |

You can also accept all default settings automatically:

```bash
git flow init -d
```

After initialization, you can start using Git Flow commands.

### Create a Feature Branch

```bash
git flow feature start login
```

### Finish a Feature Branch

```bash
git flow feature finish login
```

### Create a Release Branch

```bash
git flow release start 1.0.0
```

### Finish a Release

```bash
git flow release finish 1.0.0
```

### Create a Hotfix Branch

```bash
git flow hotfix start fix-login
```

## 6. Troubleshooting Common Issues

### Issue 1: `git: 'flow' is not a git command`

Possible causes:

- Git Flow has not been installed.
- The installation directory is missing from PATH.
- The terminal has not reloaded its environment variables.

Check whether the executable can be located:

```bash
which git-flow
```

If nothing is returned, check your installation directory and PATH configuration.

### Issue 2: `make: command not found`

This usually means that the required development tools are missing.

Install Apple's Command Line Tools:

```bash
xcode-select --install
```

### Issue 3: `xcrun: error: invalid active developer path`

This indicates that the active Xcode developer tools path is invalid or unavailable.

Reinstall or configure the Command Line Tools:

```bash
xcode-select --install
```

If they are already installed, check their configured location:

```bash
xcode-select -p
```

### Issue 4: Git Flow Is Installed but a GUI Cannot Find It

Some Git GUI applications use their own embedded Git executable instead of the system Git installation.

For example, applications such as SourceTree or other Git clients may have separate Git configurations.

Check the application's Git settings and, if supported, switch from its embedded Git installation to the system Git executable.

## Conclusion

The `git: 'flow' is not a git command` error does not mean that Git itself is broken. It usually indicates that the Git Flow extension is missing or cannot be found through PATH.

On macOS, you do not need Homebrew to install Git Flow.

You can clone the Git Flow AVH Edition repository, build it with `make`, and install it directly:

```bash
git clone https://github.com/petervanderdoes/gitflow-avh.git

cd gitflow-avh

make
sudo make install

git flow version
```

If GitHub access is inconvenient, you can also look for a Gitee mirror, but make sure the repository contains the complete and compatible AVH Edition source code before installing it.

This approach keeps the installation independent of Homebrew while giving you access to the familiar Git Flow commands.