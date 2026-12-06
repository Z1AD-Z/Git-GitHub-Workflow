# Branches

> A branch is a lightweight, movable pointer to a commit, representing an independent line of development.

## Overview

Branching allows multiple lines of work to exist simultaneously within the same repository — a new feature, a bug fix, an experiment — without any of them affecting the others until explicitly merged. This is one of Git's defining strengths relative to older version control systems, where branching was often expensive and slow.

## Why It Matters

Isolating work in branches solves a concrete problem: without branches, all changes would accumulate on a single line of history, making it impossible to work on something experimental or long-running without risking the stability of the main codebase. Branches let a team keep a deployable `main` branch stable while feature work happens in parallel, isolated lines that are only merged in once complete and reviewed.


## Core Concepts

- **Branch** — a lightweight, movable reference to a commit. It represents a line of development and automatically advances as new commits are created on that branch. Git stores branch references internally, typically as loose references in `.git/refs/heads/` or as packed references in the `packed-refs` file.

- **HEAD** — a special reference indicating the currently checked-out branch (or, in "detached HEAD" state, a specific commit rather than a branch).

- **Default branch** — the branch checked out by default in a new repository and typically treated as the authoritative, deployable line of history (commonly named `main`).

- **Divergence** — what happens when two branches each gain commits the other doesn't have, after previously sharing a common history.


## How It Works

Creating a branch does not copy any files — it creates a new pointer to the current commit. As new commits are made while that branch is checked out, the branch pointer advances to follow them; other branches remain unaffected, still pointing at their own last commit. This is why branching and switching between branches is close to instantaneous, regardless of repository size: it is a pointer operation, not a file-copying operation.

## Commands / Syntax

```bash
# List local branches (current branch marked with *)
git branch

# List all branches, including remote-tracking branches
git branch -a

# Create a new branch (does not switch to it)
git branch feature/login

# Delete a branch (only if fully merged)
git branch -d feature/login

# Force-delete a branch (even if not merged)
git branch -D feature/login

# Rename the current branch
git branch -m new-name
```

Related topics: [02-Create-Branch.md](02-Create-Branch.md), [03-Switch-Branch.md](03-Switch-Branch.md)