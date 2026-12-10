+++
title = "How to Fix Git Author Name and Email After Pushing a Commit"
slug = "fix-git-author-name-email-after-push"
date = 2026-12-09T11:00:00+08:00
lastmod = 2026-12-09T11:00:00+08:00
description = "Learn how to correct an incorrect Git author name or email in an already-pushed commit and safely update the remote branch."
categories = ["Development"]
tags = ["Git", "GitHub", "Version Control", "Git Commands"]
draft = false

toc = true

image = "cover.png"
image_alt = "Git tutorial cover showing how to fix an incorrect commit author name and email using git commit amend and git push force-with-lease."
+++

## Introduction

Have you ever pushed a commit to GitHub and then realized that the Git `user.name` or `user.email` was configured incorrectly?

This can cause your commits to display the wrong author name or fail to appear in your GitHub contribution graph.

Fortunately, if the mistake only affects your most recent commit, you can fix it without creating another commit.

The process involves three steps:

1. Update your local Git configuration.
2. Amend the most recent commit with the correct author information.
3. Force-push the corrected commit to the remote repository.

## 1. Update Your Git Configuration

First, configure the correct username and email address.

To update the configuration for the current repository only, run:

```bash
git config user.name "Your Correct Name"
git config user.email "your-correct-email@example.com"
```

If you want these settings to apply to all your local repositories, use the `--global` option:

```bash
git config --global user.name "Your Correct Name"
git config --global user.email "your-correct-email@example.com"
```

You can verify the configuration with:

```bash
git config user.name
git config user.email
```

Make sure the values are correct before proceeding.

## 2. Fix the Most Recent Commit

Since only one commit has incorrect author information, you can use `git commit --amend` to rewrite it.

Run:

```bash
git commit --amend --reset-author --no-edit
```

Here's what each option does:

- `--amend`: Replaces the most recent commit with an updated version.
- `--reset-author`: Resets the author information using the current Git configuration and updates the committer information.
- `--no-edit`: Keeps the original commit message without opening an editor.

This creates a new commit with the same changes and commit message but the corrected author information.

### Verify the Updated Commit

Before pushing, check the latest commit:

```bash
git log -1
```

You should see the correct author name and email:

```text
commit abc123...
Author: Your Correct Name <your-correct-email@example.com>
Date: ...

    Your original commit message
```

You can also inspect the author and committer separately:

```bash
git show -s --format=fuller HEAD
```

## 3. Push the Corrected Commit to the Remote Repository

Because amending a commit changes its hash, the local commit history no longer matches the remote branch.

You need to force-push the updated commit:

```bash
git push --force-with-lease origin main
```

Replace `main` with your actual branch name if necessary.

### Why Use `--force-with-lease` Instead of `--force`?

There are two commonly used force-push options:

```bash
git push --force origin main
```

```bash
git push --force-with-lease origin main
```

The difference is important:

- `--force` overwrites the remote branch without checking whether someone else has pushed new commits.
- `--force-with-lease` checks the remote branch against your locally recorded remote-tracking state before overwriting it.

The second option provides an additional safety check and is generally preferable when rewriting remote history.

If the remote branch has changed unexpectedly, Git will reject the push rather than blindly overwriting those changes.

## Important Considerations

Before rewriting a commit that has already been pushed, keep the following points in mind.

### 1. Avoid Rewriting Shared Branch History

If you are working on a personal feature branch, amending and force-pushing is usually straightforward.

However, if the commit belongs to a shared branch used by other developers, coordinate with your team first.

Rewriting published history can cause problems for anyone who has already pulled the original commit.

### 2. Check Branch Protection Rules

Some GitHub and GitLab repositories prohibit force-pushing to protected branches.

If your push is rejected because of branch protection, review the repository settings and team policies before making any changes.

Do not disable protection on a shared production branch simply to fix author metadata.

### 3. GitHub May Need Time to Update Contribution Information

After pushing the corrected commit, GitHub may take some time to refresh its contribution information.

Also, make sure the email address used in the commit is associated with your GitHub account.

You can manage your email addresses in your GitHub account settings.

## Quick Summary

If only your latest commit has incorrect Git author information and has already been pushed, the complete fix is:

```bash
# 1. Update the current repository's Git identity
git config user.name "Your Correct Name"
git config user.email "your-correct-email@example.com"

# 2. Amend the latest commit
git commit --amend --reset-author --no-edit

# 3. Verify the updated author information
git log -1

# 4. Push the corrected commit
git push --force-with-lease origin main
```

Replace the name, email, and branch with your actual values.

## Conclusion

Correcting Git author information after pushing does not require creating an additional commit.

For a single incorrect commit, `git commit --amend --reset-author --no-edit` is the simplest solution.

After verifying the updated author information, use `git push --force-with-lease` to synchronize the corrected history with the remote repository.

Always be careful when rewriting commits that have already been shared with other developers.