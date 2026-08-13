# git status

> Reports the state of the working directory and staging area relative to the current commit.

## Overview

`git status` answers three questions at any point in time: which tracked files have been modified, which changes are staged for the next commit, and which files exist but are not yet tracked by Git at all. It is the single most frequently run Git command in practice, typically checked before and after nearly every other operation.

## Why It Matters

Because Git separates the working directory, staging area, and commit history into distinct states (see [../01-Git-Fundamentals/06-Git-Architecture.md](../01-Git-Fundamentals/06-Git-Architecture.md)), it is easy to lose track of exactly what will be included in the next commit. `git status` removes the guesswork — it explicitly lists staged changes (what `git commit` will record), unstaged changes (modifications not yet added), and untracked files (new files Git has not been told to follow).

## Core Concepts

- **Tracked files** — files Git is already watching for changes, because they were previously added and committed.
- **Untracked files** — files present in the working directory that Git has never been told to track.
- **Staged changes** — modifications added to the index via `git add`, ready to be included in the next commit.
- **Unstaged changes** — modifications to tracked files that exist in the working directory but have not been staged.

## How It Works

`git status` compares three things: the current commit (`HEAD`), the staging area (index), and the working directory. Differences between `HEAD` and the index are reported as "changes to be committed." Differences between the index and the working directory are reported as "changes not staged for commit." Files present in the working directory but absent from both `HEAD` and the index are reported as "untracked files."

## Commands / Syntax

```bash
# Full status output
git status

# Condensed, single-line-per-file output
git status -s
# Output format: XY filename
#   X = staging area status, Y = working directory status
#   M = modified, A = added, D = deleted, ?? = untracked

# Show status including ignored files
git status --ignored
```

**Common mistake:** assuming a file shown as "modified" in `git status` will be included in the next commit — if it hasn't also been staged with `git add`, it won't be.

Related topics: [04-git-add.md](04-git-add.md), [07-git-diff.md](07-git-diff.md)