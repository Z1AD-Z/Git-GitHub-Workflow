# git revert

> Creates a new commit that undoes the changes introduced by a specified previous commit, without altering existing history.

## Overview

Where `git reset` rewrites history by moving a branch pointer backward, `git revert` moves forward: it computes the inverse of a target commit's changes and applies that inverse as a brand-new commit. The original commit remains in history exactly as it was; the revert commit sits alongside it, recording that it was undone and why.

## Why It Matters

On any branch that others may have already pulled from (a shared or public branch), rewriting history with `reset` and a force-push is unsafe — it can silently discard or duplicate others' work. Revert avoids this entirely by never removing or altering existing commits, making it the correct tool for undoing a change on a shared branch, including one that has already been merged and released.

## Core Concepts

- **Inverse patch** — a revert commit applies the opposite of the target commit's diff: what was added is removed, what was removed is re-added.
- **Revert of a merge commit** — reverting a merge requires specifying which parent to treat as the "mainline" (`-m`), since a merge commit has two parents and Git cannot infer which side represents the "before" state.
- **Revert conflicts** — if the codebase has changed significantly since the target commit, applying its inverse can conflict, requiring the same manual resolution process as a merge conflict.

## How It Works

`git revert <commit>` computes the diff introduced by that commit, inverts it, and attempts to apply that inverted diff to the current branch tip, then commits the result automatically (or pauses for conflict resolution if the inverse doesn't apply cleanly). The target commit itself is untouched; both it and the new revert commit exist in history.

## Commands / Syntax

```bash
# Revert a single commit
git revert a1b2c3d

# Revert without committing immediately (review before finalizing)
git revert --no-commit a1b2c3d
git commit

# Revert a range of commits
git revert HEAD~3..HEAD

# Revert a merge commit (specify the mainline parent, usually 1)
git revert -m 1 <merge-commit-hash>

# Continue after resolving a conflict during revert
git add resolved-file.js
git revert --continue

# Abort a revert in progress
git revert --abort
```

**Common mistake:** using `git reset --hard` to "undo" a commit that has already been pushed and merged — this can strand collaborators on now-diverged history; `git revert` is the correct tool once a commit has been shared.

Related topics: [02-git-reset.md](02-git-reset.md), [../03-Branches-and-Merging/05-Merge-Conflicts.md](../03-Branches-and-Merging/05-Merge-Conflicts.md)