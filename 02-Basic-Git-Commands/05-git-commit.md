# git commit

> Records the staged changes as a new snapshot in the repository's history.

## Overview

`git commit` takes whatever is currently in the staging area and permanently records it as a new commit object, with a message describing the change, an author, and a timestamp. Once committed, that snapshot becomes part of the repository's history and can be referenced, compared, or reverted to at any time.

## Why It Matters

A commit is the fundamental unit of Git history — everything else (branches, tags, merges, `log`, `blame`) is built on top of the commit graph. The quality of a project's history is largely determined by commit discipline: small, focused commits with clear messages make `git log`, `git blame`, and code review meaningfully useful; large, unfocused commits ("various fixes") make history difficult to navigate and bugs difficult to trace to their origin.

## Core Concepts

- **Commit message** — a short summary (conventionally under ~50 characters) optionally followed by a blank line and a longer body explaining the reasoning behind the change.
- **Author vs. committer** — Git distinguishes who originally wrote a change (author) from who applied it to this history (committer); these differ in workflows involving patches or rebasing, but are identical for a normal local commit.
- **Amending** — replacing the most recent commit with a new one (updated content and/or message) rather than adding a new commit on top.
- **Empty commits** — by default, Git refuses to create a commit with no staged changes, since it would carry no information.

## How It Works

`git commit` builds a tree object from the current staging area, creates a commit object referencing that tree and the current `HEAD` as its parent, and moves the current branch pointer to the new commit. If nothing has been staged, the command fails (unless `--allow-empty` is explicitly passed).

## Commands / Syntax

```bash
# Commit staged changes with a message
git commit -m "Fix null pointer in session handler"

# Stage all tracked, modified files and commit in one step
# (does NOT include new/untracked files)
git commit -am "Update config defaults"

# Amend the most recent commit (message and/or content)
git add forgotten_file.txt
git commit --amend

# Amend only the message, keeping the same content
git commit --amend -m "Corrected commit message"

# Open the configured editor for a multi-line commit message
git commit
```

**Common mistake:** using `--amend` on a commit that has already been pushed and shared with others — this rewrites history and will cause conflicts for anyone who already pulled the original commit (see [../07-Advanced-Git/02-git-reset.md](../07-Advanced-Git/02-git-reset.md) for related cautions).

Related topics: [04-git-add.md](04-git-add.md), [06-git-log.md](06-git-log.md), [../06-Professional-Git-Workflow/01-Commit-Conventions.md](../06-Professional-Git-Workflow/01-Commit-Conventions.md)