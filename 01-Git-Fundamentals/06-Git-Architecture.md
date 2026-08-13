# Git Architecture

> Git's internal model is a content-addressable object store plus a graph of commits built from those objects.

## Overview

Understanding what a `.git` directory actually contains explains why Git behaves the way it does: why commits are cheap, why identical content is stored only once, why branches are lightweight, and why history cannot be silently altered without changing commit identifiers.

## Why It Matters

Commands like `reset`, `rebase`, `cherry-pick`, and `reflog` (covered in [07-Advanced-Git](../07-Advanced-Git/)) manipulate this underlying graph directly. Without a mental model of the object store and the three working states (working directory, staging area, repository), these commands look like arbitrary incantations rather than predictable operations on a well-defined data structure.

## Core Concepts

Git has four core object types, all stored in `.git/objects` and addressed by the SHA-1 hash of their content:

- **Blob** — the content of a single file (no filename, no metadata — just raw content).
- **Tree** — a directory listing: a set of entries mapping names to blobs (files) or other trees (subdirectories).
- **Commit** — a snapshot: a pointer to a single tree (the state of the entire project at that point), the commit's parent(s), author/committer metadata, and a message.
- **Tag** (annotated) — a named, optionally signed pointer to a specific commit.

Three working areas track the state of files as they move toward being committed:

- **Working directory** — the actual files on disk.
- **Staging area (index)** — a snapshot of what will go into the next commit, built with `git add`.
- **Repository (HEAD)** — the committed history; `HEAD` is a pointer to the current branch's latest commit.

## How It Works

When a file is modified and staged with `git add`, Git computes a hash of its content and stores it as a blob object (if that exact content doesn't already exist in the object store). Running `git commit` builds a tree object representing the full directory structure from the staging area, and creates a commit object pointing to that tree and to the previous commit (its parent). The branch pointer (e.g., `refs/heads/main`) is then updated to point to this new commit, and `HEAD` — which typically points to a branch rather than directly to a commit — moves along with it.

Because objects are addressed by content hash, two files with identical content anywhere in history — even across branches or across every commit ever made — are stored as a single blob. This is also why changing any part of a commit (its content, its parent, its message) produces a different hash: the new commit is, by definition, a different object, which is why Git history is described as immutable and why operations like `rebase` create new commits rather than modifying existing ones.

## Commands / Syntax

```bash
# Inspect the object database directly
git cat-file -p <hash>          # show the content of any object
git cat-file -t <hash>          # show the type of an object (blob/tree/commit/tag)
git log --oneline --graph       # visualize the commit graph
git rev-parse HEAD              # show the current commit hash
```

Related topics: [01-What-is-Git.md](01-What-is-Git.md), [../07-Advanced-Git/05-git-reflog.md](../07-Advanced-Git/05-git-reflog.md)