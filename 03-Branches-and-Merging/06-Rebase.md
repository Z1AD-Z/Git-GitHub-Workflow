# Rebase

> Rebasing replays a sequence of commits onto a new base commit, producing a linear history instead of a merge commit.

## Overview

Where `git merge` combines two branches by creating a new commit with two parents, `git rebase` takes the commits unique to one branch and re-applies them, one by one, on top of another branch's tip — as if that work had been done starting from the newer commit all along. The result is a linear history with no merge commit.

## Why It Matters

Rebase and merge solve the same underlying problem (integrating divergent history) with different trade-offs. Merge preserves an accurate, if noisier, record of how development actually happened, including exactly when branches diverged and were reunited. Rebase produces a cleaner, linear history that's easier to read with `git log`, at the cost of rewriting commit hashes — which means rebase must never be used on commits that have already been shared with others, since it changes their identity.

## Core Concepts

- **History rewriting** — rebase creates entirely new commits (with new hashes) that replicate the changes of the originals; the original commits still exist temporarily but are abandoned once the rebase completes.
- **Interactive rebase** (`-i`) — allows editing, reordering, combining (squashing), or dropping commits during the replay, not just relocating them.
- **The golden rule of rebasing** — never rebase commits that exist in a public/shared branch that others may have already pulled; doing so creates duplicate, conflicting history for anyone who has the old commits.

## How It Works

`git rebase main` (while on a feature branch) identifies the commits unique to the current branch since it diverged from `main`, temporarily sets them aside, moves the branch pointer to the tip of `main`, and re-applies each set-aside commit in order on top of that new base — creating a new commit for each, with the same changes and message but a different parent (and therefore a different hash). If a replayed commit's changes conflict with the new base, the rebase pauses for manual resolution, just as a merge would, before continuing to the next commit.

## Commands / Syntax

```bash
# Rebase the current branch onto main
git switch feature/login
git rebase main

# Continue after resolving a conflict during rebase
git add resolved-file.js
git rebase --continue

# Abort a rebase in progress, returning to the pre-rebase state
git rebase --abort

# Interactive rebase: edit, squash, or reorder the last 3 commits
git rebase -i HEAD~3

# Rebase onto a branch after a force push is needed to update the remote
git push --force-with-lease
```

**Common mistake:** rebasing a branch that others are also working from, then force-pushing — every collaborator's local copy now has a different (old) version of those commits, causing confusing conflicts and duplicate commits when they next pull.

Related topics: [04-Merge.md](04-Merge.md), [../07-Advanced-Git/02-git-reset.md](../07-Advanced-Git/02-git-reset.md)