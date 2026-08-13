# Git Configuration

> Git behavior is controlled through a layered configuration system read from system, global (user), and local (repository) config files.

## Overview

Every commit records an author name and email, and Git's behavior — default branch name, line-ending handling, editor, merge strategy — is controlled by configuration values rather than command-line flags in most cases. Configuration is stored in plain-text `.ini`-style files and can be set at three scopes that override each other in a defined order.

## Why It Matters

Incorrect or missing configuration is the source of several common early problems: commits attributed to the wrong name/email, unwanted prompts for a commit-message editor, and line-ending mismatches that make every file in a repository appear modified on a different OS. Setting configuration correctly, once, avoids all of these.

## Core Concepts

- **System config** (`--system`) — applies to every user on the machine; stored in the Git installation's `etc` directory. Rarely used directly.
- **Global config** (`--global`) — applies to the current user across all repositories; stored in `~/.gitconfig`.
- **Local config** (`--local`, the default) — applies only to the current repository; stored in `.git/config`. Overrides global and system settings.
- **Precedence** — local overrides global, which overrides system. This allows, for example, a different commit email for one specific repository (a work project) than the global default (a personal email).

## How It Works

Configuration values are set with `git config`, which writes to the appropriate scope's file. The two settings required before making any commit are the user's name and email, since Git embeds them in every commit's metadata and has no default value for them.

Beyond identity, common configuration includes the default editor for commit messages, the default branch name for new repositories, and how Git handles line endings across operating systems — relevant when a team mixes Windows and Unix-based machines, since Windows uses CRLF line endings and Unix-based systems use LF.

## Commands / Syntax

```bash
# Identity (required before committing)
git config --global user.name "Jane Doe"
git config --global user.email "jane@example.com"

# Default branch name for new repos
git config --global init.defaultBranch main

# Default editor for commit messages
git config --global core.editor "code --wait"

# Line-ending normalization
git config --global core.autocrlf input   # macOS/Linux
git config --global core.autocrlf true    # Windows

# View effective configuration
git config --list
git config --list --show-origin   # shows which file each value came from

# Repository-specific override (run inside the repo)
git config user.email "jane.work@company.com"
```

Related topics: [04-Installing-Git.md](04-Installing-Git.md), [06-Professional-Git-Workflow/04-Gitignore.md](../06-Professional-Git-Workflow/04-Gitignore.md)