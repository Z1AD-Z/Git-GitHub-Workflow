# git log

> Displays the commit history reachable from the current (or a specified) branch.

## Overview

`git log` walks the commit graph starting from `HEAD` (or another given reference) and prints each commit's hash, author, date, and message, in reverse chronological order by default. It is the primary tool for inspecting what has happened in a repository over time.

## Why It Matters

History is only useful if it can be inspected effectively. `git log` supports filtering by author, date range, file path, and commit message content, which turns the commit graph into a searchable record — useful for locating when a bug was introduced, understanding why a piece of code exists, or auditing who changed what before a release.

## Core Concepts

- **Commit hash (SHA)** — the unique identifier of each commit; the first 7 characters are typically sufficient to reference a commit unambiguously.
- **Reachability** — `git log` shows commits reachable by following parent pointers from the starting reference; commits on unrelated or unmerged branches are not shown unless explicitly included (`--all`).
- **Graph view** — a visual representation of branching and merging, useful for understanding how divergent lines of work were combined.

## How It Works

By default, `git log` starts at `HEAD` and follows the parent pointer of each commit backward through history, printing each one it visits. Because merge commits have two (or more) parents, `git log` on a branch with merge history will include commits from both sides of each merge, interleaved by commit date unless a different traversal order is requested.

## Commands / Syntax

```bash
# Default output
git log

# One line per commit
git log --oneline

# Include a visual branch/merge graph
git log --oneline --graph --all

# Show the actual diff introduced by each commit
git log -p

# Filter by author
git log --author="Jane Doe"

# Filter by date range
git log --since="2 weeks ago" --until="yesterday"

# Filter to commits touching a specific file or path
git log -- path/to/file.js

# Search commit messages for a keyword
git log --grep="fix login"

# Show summary statistics (files changed, insertions/deletions)
git log --stat
```

**Common mistake:** confusing `git log` output for a specific branch with the full project history — `git log` only shows what's reachable from the checked-out reference; commits on other unmerged branches won't appear without `--all` or explicitly checking out that branch.

Related topics: [05-git-commit.md](05-git-commit.md), [07-git-diff.md](07-git-diff.md)