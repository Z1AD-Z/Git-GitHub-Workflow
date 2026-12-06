# git reflog

> Records a local log of every change to HEAD and branch pointers, independent of the commit graph, providing a safety net for recovering "lost" commits.

## Overview

`git log` shows history reachable by following commit parent links from a given reference — but if a commit becomes unreachable (due to a `reset --hard`, an amended commit, a deleted branch, or an abandoned rebase), it disappears from `git log` even though the commit object itself still exists in the repository. `git reflog` solves this: it independently records every position `HEAD` has pointed to, in chronological order, regardless of whether those commits are still reachable through normal history.

## Why It Matters

Reflog is the practical answer to "I think I just lost work" — a category of panic that affects nearly every Git user eventually. Because Git rarely deletes objects immediately (unreachable objects are only removed by garbage collection, which by default runs infrequently and has a grace period), a commit that seems to have vanished is very often still present and recoverable via reflog, even after operations like `reset --hard`, a bad rebase, or an accidental branch deletion.

## Core Concepts

- **Reflog is local and per-machine** — it is stored in `.git/logs`, not part of the repository's shared history, and is not transferred by clone, push, or pull. It only reflects operations performed on this specific local repository.
- **Retention** — reflog entries are subject to expiration during Git maintenance. By default, entries are retained for 90 days (`gc.reflogExpire`), while entries referring to commits that are no longer reachable from the current tip are retained for 30 days (`gc.reflogExpireUnreachable`). Unreachable Git objects are normally subject to a separate pruning grace period of 2 weeks (`gc.pruneExpire`). These are default values and can be changed through Git configuration — recovery is not guaranteed indefinitely.
- **HEAD reflog vs. branch reflog** — `git reflog` by default shows the log for `HEAD`; each branch also has its own reflog, viewable individually.

## How It Works

Every time `HEAD` moves — through a commit, checkout, merge, rebase, reset, or cherry-pick — Git appends an entry to the reflog recording the previous and new commit hash and a description of the operation. To recover lost work, the reflog is used to find the hash of the commit that existed before the destructive operation, and that commit can then be checked out directly or used as the base for a new branch.

## Commands / Syntax

```bash
# View the reflog for HEAD
git reflog

# Example output:
# a1b2c3d HEAD@{0}: reset: moving to HEAD~1
# f4e5d6c HEAD@{1}: commit: Add password reset flow

# Recover a "lost" commit by creating a new branch at its old position
git branch recovered-work f4e5d6c

# Or reset the current branch back to that point
git reset --hard f4e5d6c

# View reflog for a specific branch
git reflog show feature/login
```

**Common mistake:** assuming lost work is unrecoverable after a `reset --hard` or bad rebase and giving up — in most cases within the retention window, `git reflog` can locate the commit and full recovery is possible.

Related topics: [02-git-reset.md](02-git-reset.md), [07-Recovering-Lost-Changes.md](07-Recovering-Lost-Changes.md)