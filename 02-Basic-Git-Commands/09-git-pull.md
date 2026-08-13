# git pull

> Fetches commits from a remote branch and integrates them into the current local branch.

## Overview

`git pull` is a compound operation: it runs `git fetch` (downloading any new commits from the remote) followed by an integration step — by default, a merge — that combines those new remote commits with the local branch's own commits.

## Why It Matters

`pull` is how a local branch stays up to date with changes made by others. Running it regularly, especially before starting new work, reduces the size and frequency of merge conflicts by integrating others' changes incrementally rather than all at once at the end of a long working session.

## Core Concepts

- **Fetch + merge** — the default behavior: after downloading, Git creates a merge commit if the local and remote branches have both advanced independently (diverged).
- **Fetch + rebase** (`git pull --rebase`) — an alternative integration strategy that replays local commits on top of the fetched remote commits instead of creating a merge commit, producing a linear history.
- **Divergence** — when local and remote branches each have commits the other doesn't, requiring an explicit integration step rather than a simple fast-forward.

## How It Works

`git pull` first contacts the remote and downloads any commits not already present locally, updating the remote-tracking branch (e.g., `origin/main`). It then attempts to bring the local branch up to date: if the local branch has no commits of its own since the last sync, this is a fast-forward (the local pointer simply advances). If the local branch has diverged (has its own new commits), Git either merges or rebases, depending on configuration.

## Commands / Syntax

```bash
# Standard pull (fetch + merge)
git pull

# Pull with rebase instead of merge (linear history)
git pull --rebase

# Set rebase as the default pull behavior for this repository
git config pull.rebase true

# Fetch without integrating (inspect before merging)
git fetch origin
git log origin/main   # review incoming commits before merging
git merge origin/main
```

**Common mistake:** running `git pull` with uncommitted local changes present — Git will refuse if the incoming changes conflict with uncommitted work; stash or commit local changes first (see [../07-Advanced-Git/01-git-stash.md](../07-Advanced-Git/01-git-stash.md)).

Related topics: [08-git-push.md](08-git-push.md), [10-git-fetch.md](10-git-fetch.md), [../03-Branches-and-Merging/06-Rebase.md](../03-Branches-and-Merging/06-Rebase.md)