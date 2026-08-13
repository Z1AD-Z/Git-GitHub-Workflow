# Tags

> A tag is a fixed, named pointer to a specific commit, typically used to mark release points in a project's history.

## Overview

Unlike a branch, which moves forward automatically as new commits are added, a tag stays fixed on the commit it was created at. This makes tags suitable for marking a specific, permanent point in history — most commonly, a released version.

## Why It Matters

Branches are the wrong tool for marking a release: they're designed to move. If `main` is used to represent "the current release," there's no way to unambiguously refer back to exactly what was released as v1.0 once `main` has advanced past that point. Tags solve this by providing a permanent, unambiguous reference to a specific commit, independent of any branch's ongoing progress.

## Core Concepts

- **Lightweight tag** — simply a name pointing directly to a commit hash, with no additional metadata. Functionally similar to a branch that never moves.
- **Annotated tag** — a full Git object (like a commit) with its own author, date, message, and optional GPG signature, pointing to a commit. Recommended for release tags because it carries metadata and supports verification.
- **Tagging conventions** — most projects tag releases using [Semantic Versioning](../06-Professional-Git-Workflow/05-Semantic-Versioning.md), prefixed with `v` (e.g., `v1.4.2`).

## How It Works

Unlike branches, tags are not pushed to a remote automatically with a plain `git push` — they must be pushed explicitly, since tags are less frequently intended to sync automatically and to avoid accidentally publishing local, exploratory tags. Once pushed, GitHub can use a tag as the basis for a formal [Release](07-Releases.md).

## Commands / Syntax

```bash
# Create a lightweight tag on the current commit
git tag v1.0.0

# Create an annotated tag (recommended for releases)
git tag -a v1.0.0 -m "First stable release"

# Tag a specific (past) commit rather than HEAD
git tag -a v0.9.0 a1b2c3d -m "Beta release"

# List all tags
git tag

# View the details of an annotated tag
git show v1.0.0

# Push a single tag to the remote
git push origin v1.0.0

# Push all tags at once
git push origin --tags

# Delete a tag locally and remotely
git tag -d v0.9.0
git push origin --delete v0.9.0
```

**Common mistake:** creating a tag locally and assuming it was published — tags require an explicit `git push origin <tag>` (or `--tags`); they are not included in an ordinary `git push` of a branch.

Related topics: [07-Releases.md](07-Releases.md), [../07-Advanced-Git/06-git-tag.md](../07-Advanced-Git/06-git-tag.md)