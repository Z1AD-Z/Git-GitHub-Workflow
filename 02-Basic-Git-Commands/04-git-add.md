# git add

> Moves changes from the working directory into the staging area, marking them to be included in the next commit.

## Overview

`git add` is the mechanism behind Git's two-step commit process: rather than committing every modified file automatically, changes must be explicitly staged first. This allows a developer to build a commit out of only part of their current changes — for example, staging a bug fix while leaving unrelated, still-in-progress edits unstaged.

## Why It Matters

The staging area exists because real-world editing sessions rarely produce changes that belong in a single, clean commit. A developer might fix a bug, refactor a nearby function, and add debug logging, all in one working session — but these are three logically distinct changes that should ideally become three separate, well-described commits (see [../06-Professional-Git-Workflow/01-Commit-Conventions.md](../06-Professional-Git-Workflow/01-Commit-Conventions.md)). `git add` allows selecting exactly which changes go into which commit, rather than forcing an all-or-nothing commit of every modification.

## Core Concepts

- **Staging area (index)** — an intermediate snapshot between the working directory and the repository history.
- **Selective staging** — adding only specific files, or even specific portions of a file's changes, rather than everything at once.
- **Re-staging** — if a staged file is modified again afterward, the new changes are not automatically included; `git add` must be run again to stage the latest version.

## How It Works

`git add <file>` computes the current content of the specified file, stores it as a blob object if not already present in the object database, and updates the index to reference that blob for that path. This is why `git status` distinguishes "staged" from "unstaged" changes to the same file: the index holds a specific snapshot, separate from whatever the working directory currently contains.

## Commands / Syntax

```bash
# Stage a specific file
git add path/to/file.txt

# Stage multiple files
git add file1.txt file2.txt

# Stage all changes in the current directory and subdirectories
git add .

# Stage all changes across the entire repository
git add -A

# Interactively choose which changes (even within a file) to stage
git add -p

# Unstage a file (without discarding its changes)
git restore --staged path/to/file.txt
```

**Common mistake:** running `git add .` out of habit and accidentally staging unrelated or unfinished changes, temporary files, or secrets that should have been excluded via `.gitignore` (see [../06-Professional-Git-Workflow/04-Gitignore.md](../06-Professional-Git-Workflow/04-Gitignore.md)).

Related topics: [03-git-status.md](03-git-status.md), [05-git-commit.md](05-git-commit.md)