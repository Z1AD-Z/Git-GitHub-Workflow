# git cherry-pick

> Applies the changes from a specific commit on one branch onto a different branch, as a new commit.

## Overview

`git cherry-pick <commit>` takes the diff introduced by a single commit — regardless of which branch it currently lives on — and applies it to the current branch, creating a new commit with the same changes and (by default) the same message and authorship metadata.

## Why It Matters

Cherry-pick solves a specific, narrow problem: needing one particular change from another branch without merging that branch's entire history. The canonical case is a hotfix — a critical bug fix committed on a `develop` or feature branch needs to reach a `release` or `main` branch immediately, without also pulling in unrelated, unfinished work from the branch it was committed on.

## Core Concepts

- **Single-commit scope** — cherry-pick operates on individual commits, not ranges of history by default (though a range can be specified), unlike `merge`, which integrates an entire branch's divergent history.
- **New commit identity** — the cherry-picked commit is a new object with a new hash, even though its content and message match the original; the two commits are related in content but distinct in identity.
- **Cherry-pick conflicts** — if the target branch has diverged significantly from the commit's original context, applying it can conflict, requiring the same resolution process as a merge.

## How It Works

Cherry-pick computes the diff between the specified commit and its parent, then attempts to apply that diff to the current branch's tip — effectively treating the commit as a standalone patch, independent of the rest of its original branch's history. If successful, a new commit is created on the current branch with that change.

## Commands / Syntax

```bash
# Cherry-pick a single commit onto the current branch
git switch release/2.4
git cherry-pick a1b2c3d

# Cherry-pick without committing immediately (review/adjust first)
git cherry-pick --no-commit a1b2c3d

# Cherry-pick a range of commits
git cherry-pick a1b2c3d^..f4e5d6c

# Continue after resolving a conflict during cherry-pick
git add resolved-file.js
git cherry-pick --continue

# Abort a cherry-pick in progress
git cherry-pick --abort
```

**Common mistake:** overusing cherry-pick as a substitute for a proper merge or rebase strategy — repeatedly cherry-picking individual commits between long-lived branches tends to produce duplicate, hard-to-reconcile history over time; it is best reserved for the specific, occasional case of one urgent, isolated fix.

Related topics: [03-git-revert.md](03-git-revert.md), [../03-Branches-and-Merging/04-Merge.md](../03-Branches-and-Merging/04-Merge.md)