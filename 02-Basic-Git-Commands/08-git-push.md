# git push

> Uploads local commits to a remote repository, updating the corresponding branch there.

## Overview

`git push` synchronizes a local branch's history with its counterpart on a remote (typically `origin`). It is the operation that makes local commits visible to collaborators and to platforms like GitHub.

## Why It Matters

Commits exist only locally until pushed. Work that is committed but never pushed is invisible to collaborators, absent from GitHub's web interface, and vulnerable to loss if the local machine fails. `push` is also where Git enforces safety around history rewriting: by default, it refuses to overwrite remote history that the local branch doesn't already contain, preventing accidental loss of others' work.

## Core Concepts

- **Fast-forward push** — the normal case: the remote branch's history is a strict prefix of the local branch's history, so the remote pointer simply advances.
- **Rejected push (non-fast-forward)** — occurs when the remote branch has commits the local branch doesn't have (usually because someone else pushed first); resolved by pulling/merging or rebasing before pushing again.
- **Upstream branch** — the remote branch a local branch is configured to push to and pull from by default, set once with `-u` and remembered thereafter.
- **Force push** (`--force` / `--force-with-lease`) — explicitly overwrites remote history; necessary after rewriting local history (e.g., an interactive rebase) but dangerous on shared branches.

## How It Works

`git push <remote> <branch>` sends any commits in the local branch's history that the remote doesn't already have, then attempts to move the remote branch pointer forward to match. If the remote pointer cannot be moved forward without discarding commits (because the histories have diverged), the push is rejected unless force is explicitly requested.

## Commands / Syntax

```bash
# Push a branch, setting it to track the remote branch for future pushes/pulls
git push -u origin main

# Subsequent pushes on that branch (once tracking is set)
git push

# Push a new local branch to the remote for the first time
git push -u origin feature/new-login

# Force push (overwrite remote history) — use with caution
git push --force

# Safer force push: fails if the remote has commits you haven't seen
git push --force-with-lease

# Delete a remote branch
git push origin --delete feature/old-branch
```

**Common mistake:** using `--force` instead of `--force-with-lease` on a shared branch — a plain force push will silently discard a collaborator's commits if they pushed between your last fetch and your push; `--force-with-lease` aborts instead of overwriting unseen changes.

Related topics: [09-git-pull.md](09-git-pull.md), [../07-Advanced-Git/02-git-reset.md](../07-Advanced-Git/02-git-reset.md)