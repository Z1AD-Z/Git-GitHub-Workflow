# Creating Branches

> New branches are created from the current commit (or any specified commit) and initially point to the same history as their starting point.

## Overview

Creating a branch establishes a new named pointer without altering any existing history. From the moment of creation, the new branch and its source diverge only when new commits are added to one or the other.

## Why It Matters

Deciding *where* to branch from matters as much as the act of branching itself. Branching from an outdated or unstable point in history (rather than the current tip of `main`) can mean a feature branch is missing recent fixes, leading to avoidable merge conflicts or regressions later. Standard practice is to branch from an up-to-date `main` (or the relevant integration branch) at the start of new work.

## Core Concepts

- **Base commit** — the commit a new branch starts from; by default, the currently checked-out commit.
- **Branching from a specific point** — a branch can be created from any commit, tag, or other branch, not only the current `HEAD`.
- **Naming conventions** — structured branch names (`feature/`, `fix/`, `hotfix/`) communicate intent and are covered in [../06-Professional-Git-Workflow/03-Branch-Naming.md](../06-Professional-Git-Workflow/03-Branch-Naming.md).

## How It Works

`git branch <name>` (or `git checkout -b <name>` / `git switch -c <name>`, which create and switch in one step) creates a new ref file pointing at the current commit hash. No files are copied or modified. If a different starting point is specified, Git resolves that reference to a commit hash and points the new branch there instead.

## Commands / Syntax

```bash
# Create a branch from the current commit (does not switch to it)
git branch feature/checkout-flow

# Create and switch to a new branch in one step (modern syntax)
git switch -c feature/checkout-flow

# Create and switch to a new branch in one step (legacy syntax)
git checkout -b feature/checkout-flow

# Create a branch starting from a specific commit
git branch hotfix/urgent-patch a1b2c3d

# Create a branch starting from another branch (not the current one)
git branch feature/next-step main

# Create a branch starting from a remote branch, tracking it
git switch -c feature/x origin/feature/x
```

**Common mistake:** creating a feature branch from an outdated local `main` without first pulling — leading to a branch that's missing recent history and will require extra conflict resolution when eventually merged back.

Related topics: [01-Branches.md](01-Branches.md), [03-Switch-Branch.md](03-Switch-Branch.md)