# Commit Conventions

> Commit conventions are agreed rules for what a commit should contain and how its message should be written, aimed at keeping history useful over time.

## Overview

A commit is more than a save point — it is a permanent, citable record used for code review, debugging (`git blame`, `git bisect`), and understanding why a change was made months or years later. Commit conventions exist to keep that record consistently useful rather than an arbitrary log of "wip," "fix," and "更新" scattered across a project's history.

## Why It Matters

Poor commit discipline has real costs beyond aesthetics: `git bisect` (used to find which commit introduced a bug) is far less effective when commits bundle unrelated changes together, since a single commit implicating a bug might also contain five unrelated changes to sort through. `git blame`, used to understand why a specific line exists, is only useful if the commit it points to has a message explaining that reasoning, not just "update file."

## Core Concepts

- **Atomic commits** — each commit represents one logical, self-contained change; if a commit's message needs "and" to describe it, it's often two commits.
- **Imperative mood** — commit messages are conventionally written as commands ("Fix login bug," not "Fixed login bug" or "Fixes login bug"), matching the phrasing Git itself uses (e.g., "Merge branch...").
- **Subject and body** — a short summary line (ideally under ~50 characters), optionally followed by a blank line and a longer explanation of *why* the change was made, not just what.
- **Conventional Commits** — a specific, widely adopted formal convention layering structured prefixes onto this practice; covered in detail in [02-Conventional-Commits.md](02-Conventional-Commits.md).

## How It Works

Good commit discipline is enforced through habit and, optionally, tooling (commit-msg hooks, CI checks on PR titles) rather than anything Git enforces natively. The practical workflow is to stage only the changes belonging to one logical unit (`git add -p` for partial staging — see [../02-Basic-Git-Commands/04-git-add.md](../02-Basic-Git-Commands/04-git-add.md)), write a message describing that unit specifically, and repeat for each distinct change rather than batching everything into one commit at the end of a session.

## Commands / Syntax

```bash
# Good: focused, imperative, explains why in the body
git commit -m "Fix race condition in session cleanup

The cleanup job could run before the write it depended on had
been flushed, occasionally deleting active sessions. Add an
explicit flush before the cleanup check."

# Poor: vague, past tense, no context
git commit -m "fixed stuff"

# Stage only part of a file's changes for an atomic commit
git add -p path/to/file.js
git commit -m "Extract validation logic into separate function"
```

Related topics: [02-Conventional-Commits.md](02-Conventional-Commits.md), [../02-Basic-Git-Commands/05-git-commit.md](../02-Basic-Git-Commands/05-git-commit.md)