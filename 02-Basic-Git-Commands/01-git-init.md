# git init

> Initializes a new, empty Git repository in the current directory (or a specified path).

## Overview

`git init` creates a `.git` subdirectory containing the object database, refs, and configuration needed for Git to track the surrounding directory. It does not create or modify any of the project's existing files — it only adds the tracking infrastructure.

## Why It Matters

`git init` is the starting point for any project that does not yet have version control, as opposed to `git clone`, which is used when a remote repository already exists. Choosing the wrong one is a common beginner mistake: running `init` on a directory that should have been cloned from GitHub disconnects it from the remote history entirely, requiring a separate `git remote add` step to reconnect it.

## Core Concepts

- **`.git` directory** — the entire repository's data lives here. Deleting it removes all version history while leaving the working files untouched.
- **Bare repository** (`--bare`) — a repository with no working directory, containing only the `.git` contents directly. Used for repositories that exist solely to be pushed to and pulled from (a "central" server), not to be worked in directly.
- **Default branch name** — since Git 2.28, the name of the first branch created by `init` is configurable (historically `master`, commonly `main` today).

## How It Works

Running `git init` in a directory sets up the object store, an empty staging area, and `HEAD` pointing to an unborn branch (a branch reference that will be created on the first commit). No commits exist yet, and `git status` will report the branch as having "no commits yet."

## Commands / Syntax

```bash
# Initialize a repository in the current directory
git init

# Initialize with a specific default branch name
git init -b main

# Initialize a new directory (creates it if it doesn't exist)
git init my-project

# Initialize a bare repository (used as a remote/server target)
git init --bare
```

**Common mistake:** running `git init` inside a directory that is already part of another Git repository (e.g., initializing a nested repo inside an existing project) creates a separate, disconnected history rather than a subdirectory of the parent repository.

Related topics: [02-git-clone.md](02-git-clone.md)