# Switching Branches

> Switching branches updates the working directory to match the target branch's snapshot and moves HEAD to point to it.

## Overview

When switching from one branch to another, Git replaces the contents of the working directory with the files as they exist at the tip of the target branch, and updates `HEAD` to point there. Files that differ between the two branches are changed on disk; files that are identical are left untouched.

## Why It Matters

Switching is how work moves between isolated lines of development — from a feature branch back to `main` to pull in a fix, for example. Understanding what does and doesn't carry over during a switch (uncommitted changes, in particular) prevents two common problems: losing uncommitted work, or accidentally carrying uncommitted changes onto a branch where they don't belong.

## Core Concepts

- **Clean working directory requirement** — Git will refuse to switch branches if doing so would overwrite uncommitted changes to a file that differs between the current and target branch.
- **Detached HEAD** — checking out a specific commit (rather than a branch) puts Git into a state where `HEAD` points directly at a commit; new commits made in this state aren't attached to any branch and can be lost unless a new branch is created from them.
- **`switch` vs. `checkout`** — `git switch` (Git 2.23+) was introduced specifically for changing branches, splitting off from the older, more overloaded `git checkout`, which also handles restoring files and detached HEAD.

## How It Works

`git switch <branch>` compares the target branch's tree to the current one and updates every file in the working directory that differs, leaving matching files untouched for performance. It then updates `HEAD` to reference the new branch. If uncommitted changes exist in a file that would be overwritten by this process, the switch is aborted with an error rather than silently discarding those changes.

## Commands / Syntax

```bash
# Switch to an existing branch
git switch feature/login

# Switch to the previous branch (like `cd -`)
git switch -

# Legacy syntax (still widely used)
git checkout feature/login

# Check out a specific commit directly (detached HEAD)
git switch --detach a1b2c3d

# Create a new branch from the current detached state
git switch -c recovered-work
```

**Common mistake:** making commits while in detached HEAD state, then switching to another branch — those commits become unreachable from any branch and are only recoverable via `git reflog` (see [../07-Advanced-Git/05-git-reflog.md](../07-Advanced-Git/05-git-reflog.md)) unless a branch was created to hold them.

Related topics: [01-Branches.md](01-Branches.md), [../07-Advanced-Git/01-git-stash.md](../07-Advanced-Git/01-git-stash.md)