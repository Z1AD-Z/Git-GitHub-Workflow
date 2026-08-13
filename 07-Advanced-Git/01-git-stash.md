# git stash

> Temporarily shelves uncommitted changes, restoring a clean working directory without committing incomplete work.

## Overview

`git stash` saves the current state of the working directory and staging area, then reverts both to match `HEAD`, leaving a clean working tree. The shelved changes are stored on a stack and can be reapplied later, on the same branch or a different one.

## Why It Matters

Certain operations — switching branches, pulling, checking out a different commit — require a clean working directory (see [../03-Branches-and-Merging/03-Switch-Branch.md](../03-Branches-and-Merging/03-Switch-Branch.md)). Without stash, the only options when interrupted mid-task would be committing incomplete, non-functional work just to clear the way, or losing the changes entirely. Stash provides a third option: set the work aside safely, do the other task, and come back to it.

## Core Concepts

- **Stash stack** — stashes are stored as a LIFO stack; multiple stashes can exist simultaneously, referenced by index (`stash@{0}`, `stash@{1}`, ...).
- **Stash includes** — by default, tracked modified/staged files; untracked and ignored files are excluded unless explicitly included.
- **Applying vs. popping** — `apply` restores a stash's changes but keeps it on the stack; `pop` restores and removes it from the stack in one step.

## How It Works

`git stash` creates a special commit-like object representing the difference between the working directory/index and `HEAD`, then resets both to match `HEAD`. This object isn't part of the normal commit history (it won't appear in `git log`) but is tracked in a separate reference (`refs/stash`) until applied or dropped.

## Commands / Syntax

```bash
# Stash current changes (tracked files only, by default)
git stash

# Stash with a descriptive message
git stash push -m "WIP: refactor auth middleware"

# Include untracked files in the stash
git stash -u

# List all stashes
git stash list

# Reapply the most recent stash and remove it from the stack
git stash pop

# Reapply a specific stash without removing it
git stash apply stash@{1}

# View the contents of a stash without applying it
git stash show -p stash@{0}

# Discard a specific stash
git stash drop stash@{1}

# Discard all stashes
git stash clear
```

**Common mistake:** forgetting a stash exists — stashed work is easy to lose track of since it doesn't appear in normal history views; `git stash list` should be checked periodically if stash is used often.

Related topics: [../03-Branches-and-Merging/03-Switch-Branch.md](../03-Branches-and-Merging/03-Switch-Branch.md)