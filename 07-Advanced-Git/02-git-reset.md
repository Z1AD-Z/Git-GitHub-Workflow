# git reset

> Moves the current branch pointer to a specified commit, with configurable effects on the staging area and working directory.

## Overview

`git reset` is one of Git's most powerful and most misused commands because it operates at three different levels of impact, controlled by a flag: it can move only the branch pointer, move the pointer and update the staging area, or move the pointer and overwrite the working directory entirely.

## Why It Matters

Reset's three modes address fundamentally different needs, and confusing them is a common source of accidental data loss — specifically, `--hard` discards working directory changes irreversibly (outside of `reflog` recovery). Understanding exactly what each mode affects is necessary before using this command on anything that isn't disposable.

## Core Concepts

- **`--soft`** — moves the branch pointer only. Staged and working directory changes are untouched; effectively "undoes" a commit while keeping everything staged, ready to be recommitted differently.
- **`--mixed`** (default) — moves the branch pointer and resets the staging area to match, but leaves the working directory untouched. Undoes commits and staging, but keeps the actual file changes.
- **`--hard`** — moves the branch pointer, resets the staging area, and overwrites the working directory to match the target commit exactly. Any uncommitted changes are permanently discarded.
- **Reset vs. revert** — reset rewrites history by moving where the branch points (dangerous on shared branches); revert (see [03-git-revert.md](03-git-revert.md)) adds a new commit that undoes a previous one, preserving history — the safer option for shared branches.

## How It Works

`git reset <mode> <commit>` moves the current branch's ref to point at `<commit>`. Depending on the mode, it additionally updates the index (`--mixed`, `--hard`) and the working directory (`--hard` only) to match that commit's snapshot. Commits that were on the branch but are no longer reachable after the reset aren't immediately deleted — they remain in the object database and are recoverable via `git reflog` until eventually garbage-collected.

## Commands / Syntax

```bash
# Undo the last commit, keep changes staged (recommit with a different message)
git reset --soft HEAD~1

# Undo the last commit, keep changes but unstaged (default mode)
git reset HEAD~1
# equivalent to:
git reset --mixed HEAD~1

# Undo the last commit AND discard all its changes entirely (irreversible in the working dir)
git reset --hard HEAD~1

# Unstage a specific file without discarding its changes (mixed reset on one path)
git reset path/to/file.js

# Reset the current branch to match a remote branch exactly
git fetch origin
git reset --hard origin/main
```

**Common mistake:** running `git reset --hard` without realizing it permanently discards uncommitted work — always confirm with `git status` and `git diff` first, and remember that only *committed* history is recoverable via `git reflog`; uncommitted changes discarded by `--hard` generally are not.

Related topics: [03-git-revert.md](03-git-revert.md), [05-git-reflog.md](05-git-reflog.md)