# git diff

> Shows line-by-line differences between two states of the repository — working directory, staging area, commits, or branches.

## Overview

`git diff` compares two snapshots and prints the differences in unified diff format: lines removed prefixed with `-`, lines added prefixed with `+`, and surrounding unchanged lines for context. Which two snapshots are compared depends on the arguments passed; run with no arguments, it compares the working directory against the staging area.

## Why It Matters

`git status` reports *that* something changed; `git diff` shows *what* changed, at the line level. This is essential before staging or committing — reviewing a diff catches unintended changes (leftover debug statements, accidental deletions, formatting-only noise) before they become part of permanent history.

## Core Concepts

- **Working tree vs. index** (`git diff`) — unstaged changes: what's on disk that hasn't been added yet.
- **Index vs. HEAD** (`git diff --staged`) — staged changes: what will be included in the next commit.
- **Commit vs. commit** (`git diff commit1 commit2`) — differences between any two arbitrary points in history.
- **Branch vs. branch** (`git diff branchA branchB`) — differences between the tips of two branches.

## How It Works

Git computes a diff by comparing the tree objects (or working-directory content) of the two snapshots being compared, using a line-based diffing algorithm (Myers diff by default) to determine the minimal set of insertions and deletions that transform one into the other.

## Commands / Syntax

```bash
# Unstaged changes (working directory vs. staging area)
git diff

# Staged changes (staging area vs. last commit)
git diff --staged
# or equivalently
git diff --cached

# Difference between two commits
git diff <commit1> <commit2>

# Difference between two branches
git diff main feature/login

# Diff limited to a specific file
git diff -- path/to/file.js

# Summary of changes only (files + line counts, no content)
git diff --stat

# Word-level (not line-level) diff — useful for prose/documentation
git diff --word-diff
```

**Common mistake:** running plain `git diff` and seeing no output after staging a file with `git add` — the changes have moved from "unstaged" to "staged," so `git diff --staged` is needed to view them.

Related topics: [03-git-status.md](03-git-status.md), [06-git-log.md](06-git-log.md)