# .gitignore

> `.gitignore` specifies intentionally untracked files that Git should not stage, commit, or report as untracked.

## Overview

Not every file in a project directory belongs in version control: build output, dependency directories, environment-specific configuration, editor settings, and secrets are all things a project needs on disk but should not track. `.gitignore` is a plain-text file, placed anywhere in the repository, listing patterns for paths Git should ignore.

## Why It Matters

Without a `.gitignore`, developers must remember to avoid staging build artifacts and local configuration on every single commit — a habit that inevitably fails eventually. The consequences range from a bloated repository (megabytes of `node_modules` committed by accident) to serious security incidents (an API key or credentials file committed and pushed to a public repository, which — because Git history is effectively permanent, see [../01-Git-Fundamentals/06-Git-Architecture.md](../01-Git-Fundamentals/06-Git-Architecture.md) — cannot be fully undone by simply deleting the file in a later commit).

## Core Concepts

- **Pattern matching** — `.gitignore` supports glob patterns: `*.log` ignores all files ending in `.log`; `build/` ignores an entire directory; `!important.log` re-includes a specific file that would otherwise be excluded by a broader pattern.
- **Scope** — a `.gitignore` file applies to the directory it's in and all subdirectories; multiple `.gitignore` files can exist at different levels of a repository.
- **Already-tracked files** — adding a pattern to `.gitignore` does not untrack a file that was already committed; it only prevents *new*, currently-untracked files matching that pattern from being added.
- **Global gitignore** — a per-user, machine-wide ignore file (for things like OS or editor artifacts that have nothing to do with the project itself), configured once rather than repeated in every repository.

## How It Works

When `git status` or `git add` considers whether to report/stage a file, it checks that file's path against every applicable `.gitignore` pattern (from the repository root down to the file's directory). Matching files are skipped from untracked-file listings and excluded from `git add .` unless explicitly forced.

## Commands / Syntax

```bash
# Example .gitignore entries
node_modules/
.env
*.log
dist/
.DS_Store

# Force-add a file that matches a .gitignore pattern (rare, deliberate)
git add -f path/to/ignored-file

# Stop tracking a file that was committed before being added to .gitignore
git rm --cached path/to/file
git commit -m "chore: stop tracking generated file"

# Configure a global gitignore for OS/editor files across all repos
git config --global core.excludesfile ~/.gitignore_global
```

**Common mistake:** committing a secrets file (`.env`, API keys) before adding it to `.gitignore` — once pushed, it exists permanently in history and must be treated as compromised (rotate the credential) rather than assumed safe after deletion.

Related topics: [../01-Git-Fundamentals/06-Git-Architecture.md](../01-Git-Fundamentals/06-Git-Architecture.md), [../../.gitignore](../.gitignore)