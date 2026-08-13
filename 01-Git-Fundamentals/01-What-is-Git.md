# What is Git

> Git is a distributed version control system that tracks changes to files over time and coordinates work on those files among multiple people.

## Overview

Before Git, most version control systems (CVS, Subversion) were centralized: a single server held the authoritative history, and developers checked files in and out from it. This created two structural problems — the server was a single point of failure, and every operation (viewing history, committing, branching) required network access to that server.

Git, created by Linus Torvalds in 2005 to manage the Linux kernel source, is distributed instead: every clone of a repository is a full copy of the project's entire history, not just its current state. There is no requirement for a central server; any two Git repositories can synchronize with each other directly.

## Why It Matters

The Linux kernel had a specific set of requirements that shaped Git's design: thousands of contributors, no central authority who could review every change, and a need to work offline (many kernel contributors did not have reliable internet access in 2005). A centralized system couldn't handle that scale of parallel, disconnected work. Git solves this by making history-tracking and branching operations local and instantaneous, and by making merging between independent lines of work a first-class, well-supported operation rather than an exceptional case.

This matters for any project, not just the kernel: distributed history means you can commit, branch, and inspect history without a network connection; full local history means operations like `log`, `diff`, and `blame` are fast because they don't touch a server; and cheap branching makes it practical to isolate every feature, fix, or experiment in its own line of development.

## Core Concepts

- **Repository (repo)** — a directory tracked by Git, containing both the working files and the complete history of changes, stored in a hidden `.git` directory.
- **Commit** — a snapshot of the repository's tracked files at a point in time, along with metadata (author, timestamp, message, and a reference to its parent commit(s)).
- **Working directory, staging area, repository** — the three states a change moves through: edited on disk, staged for the next commit, and committed to history.
- **Distributed** — every clone contains the full history; there is no functional difference between a "server" copy and a "developer" copy of a repository, only a convention about which one is treated as authoritative.

## How It Works

Git models a project's history as a directed acyclic graph (DAG) of commits. Each commit points to its parent (or parents, for a merge commit), and each commit references a snapshot of the entire project tree at that point — not a diff against the previous version, though Git computes and displays diffs on demand. This graph structure is what allows branching and merging to be cheap: a branch is simply a movable pointer to a commit, and merging is the process of combining the graph history of two branches into a new commit with multiple parents.

Content is stored using a content-addressable model: files, trees (directories), and commits are all stored as objects identified by the SHA-1 (or, in newer configurations, SHA-256) hash of their content. If two files have identical content, Git stores that content only once, regardless of how many commits or branches reference it.

## Commands / Syntax

Git itself has no single "start" command beyond initializing or cloning a repository:

```bash
# Check the installed Git version
git --version

# Initialize a new repository in the current directory
git init

# Clone an existing repository
git clone https://github.com/user/repo.git
```

Related topics: [02-Git-vs-GitHub.md](02-Git-vs-GitHub.md), [06-Git-Architecture.md](06-Git-Architecture.md)