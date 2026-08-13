# Recovering Lost Changes

> A practical, scenario-based guide to recovering work after common accidental-loss situations, using the tools covered elsewhere in this section.

## Overview

This document consolidates the recovery techniques from [02-git-reset.md](02-git-reset.md) and [05-git-reflog.md](05-git-reflog.md) into direct responses to specific, common situations, rather than abstract command descriptions.

## Why It Matters

In the moment a mistake happens, the useful thing is a direct answer to "what do I run right now," not a general explanation of how reflog works. This document is written as a lookup reference for exactly that situation.

## Core Concepts

- **Committed work is almost always recoverable** — as long as a change was committed at some point, it exists as an object in the repository and is very likely still recoverable via `reflog`, even if no branch currently points to it.
- **Uncommitted work is fragile** — changes that were never staged or committed exist only in the working directory (or, if staged, briefly in the index) and are not covered by reflog; they can be lost permanently by operations like `checkout`, `reset --hard`, or `clean`.
- **Act quickly, but don't panic-run more destructive commands** — running additional `reset --hard` or `clean` commands while trying to "fix" a mistake risks compounding the data loss; check `reflog` and `status` before taking further action.

## How It Works

Recovery techniques differ based on what was lost and whether it had been committed.

## Commands / Syntax

**"I deleted a branch and it had commits I needed."**
```bash
git reflog                      # find the commit hash the branch last pointed to
git branch recovered-branch <hash>
```

**"I ran `git reset --hard` and lost commits."**
```bash
git reflog                      # find the pre-reset commit hash
git reset --hard <hash>         # restore to that point
```

**"I amended a commit and want the original back."**
```bash
git reflog                      # the pre-amend commit is still listed
git checkout <hash> -- .        # or reset --hard to fully restore it
```

**"I discarded uncommitted changes with `git checkout -- .` or `git restore .` and need them back."**
```bash
# Not recoverable via reflog — these changes were never committed.
# Check editor local history / backup files / IDE undo as a last resort.
```

**"I deleted an untracked file with `git clean`."**
```bash
# Not recoverable through Git — git clean removes untracked files
# outside of Git's object database entirely. Always run with --dry-run first:
git clean -n     # preview what would be deleted, before running -f
```

**"My rebase went wrong and I want to abort mid-way."**
```bash
git rebase --abort              # while still in progress
# If already completed and pushed was avoided:
git reflog                      # find the pre-rebase branch tip
git reset --hard <hash>
```

Related topics: [02-git-reset.md](02-git-reset.md), [05-git-reflog.md](05-git-reflog.md), [../11-Reference/Troubleshooting.md](../11-Reference/Troubleshooting.md)