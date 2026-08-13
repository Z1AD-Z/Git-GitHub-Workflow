# git fetch

> Downloads commits, branches, and tags from a remote repository without modifying the current local branch.

## Overview

`git fetch` updates the local copy of the remote's state (remote-tracking branches such as `origin/main`) but does not touch the working directory or the currently checked-out branch. It is the "safe" half of what `git pull` does automatically — download without integrating.

## Why It Matters

Fetching separately from merging gives control over when and how remote changes are incorporated. It allows inspecting incoming commits (`git log origin/main`) or comparing them (`git diff main origin/main`) before deciding whether to merge, rebase, or ignore them — useful when reviewing a large batch of changes before pulling them into active work.

## Core Concepts

- **Remote-tracking branch** — a local reference (e.g., `origin/main`) that mirrors the state of a branch on the remote as of the last fetch; it is updated by `fetch`, not by local commits.
- **Non-destructive** — `fetch` never modifies the working directory, the staging area, or local branches; it only updates remote-tracking references.
- **Stale remote-tracking branches** — because `fetch` only runs when invoked, a remote-tracking branch can be outdated relative to the actual remote until the next fetch.

## How It Works

`git fetch <remote>` connects to the remote, determines which objects (commits, trees, blobs) exist there but not locally, downloads them, and updates the remote-tracking references to match the remote's current branch tips. No merge or rebase is performed — the local branches remain exactly as they were before the fetch.

## Commands / Syntax

```bash
# Fetch from the default remote (origin)
git fetch

# Fetch from a specific remote
git fetch upstream

# Fetch and remove remote-tracking branches for deleted remote branches
git fetch --prune

# Fetch all configured remotes
git fetch --all

# Inspect what was fetched before integrating
git log HEAD..origin/main --oneline   # commits on remote not yet local
git diff HEAD origin/main             # full diff of incoming changes
```

**Common mistake:** assuming `git fetch` updates the working directory or current branch — it doesn't. Files on disk remain unchanged until an explicit `merge`, `rebase`, or `pull` is run.

Related topics: [09-git-pull.md](09-git-pull.md), [08-git-push.md](08-git-push.md)