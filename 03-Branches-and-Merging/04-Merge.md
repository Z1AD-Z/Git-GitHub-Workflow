# Merge

> Merging integrates the changes from one branch into another, combining their histories.

## Overview

`git merge <branch>` takes the changes made on the specified branch and applies them to the currently checked-out branch. Depending on how the two branches' histories relate, this results either in a simple pointer move (fast-forward) or a new commit that ties the two histories together (a merge commit).

## Why It Matters

Merging is how isolated work (see [01-Branches.md](01-Branches.md)) gets integrated back into the shared codebase. Understanding the difference between a fast-forward and a true merge matters because it affects what the resulting history looks like: fast-forwards produce a clean, linear history with no trace that a branch existed, while merge commits preserve an explicit record of when and how divergent work was combined — a trade-off relevant to the branching strategies in [07-Branch-Strategies.md](07-Branch-Strategies.md).

## Core Concepts

- **Fast-forward merge** — occurs when the target branch has no commits of its own since the source branch diverged; Git simply moves the target branch's pointer forward to match the source. No new commit is created.
- **Three-way merge** — occurs when both branches have diverged (each has commits the other lacks); Git creates a new commit with two parents, combining both histories.
- **Merge base** — the most recent common ancestor commit of the two branches being merged; used as the reference point for computing what changed on each side.
- **Merge conflict** — when the same region of a file was changed differently on both branches, requiring manual resolution (see [05-Merge-Conflicts.md](05-Merge-Conflicts.md)).

## How It Works

Git first identifies the merge base — the most recent commit common to both branches. It then computes what changed between the merge base and each branch tip, and applies both sets of changes to produce the merged result. If the changes don't overlap, this is automatic. If both branches modified the same lines, Git flags a conflict and pauses the merge for manual resolution. Once resolved (or if no conflicts exist), Git creates a merge commit with both branch tips as parents, unless the merge was a fast-forward, in which case no new commit is needed.

## Commands / Syntax

```bash
# Merge a branch into the current branch
git switch main
git merge feature/login

# Force a merge commit even when a fast-forward is possible
git merge --no-ff feature/login

# Abort a merge in progress (e.g., after a conflict, before resolving)
git merge --abort

# Preview what would be merged without merging
git diff main..feature/login
```

**Common mistake:** forgetting to switch to the target branch before merging — `git merge feature/login` merges *into* the currently checked-out branch, so running it while still on `feature/login` merges `main` into the feature branch rather than the other way around.

Related topics: [05-Merge-Conflicts.md](05-Merge-Conflicts.md), [06-Rebase.md](06-Rebase.md)