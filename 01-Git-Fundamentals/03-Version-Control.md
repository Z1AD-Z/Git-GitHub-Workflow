# Version Control

> Version control is the practice of recording changes to a set of files over time so that specific versions can be recalled, compared, and restored later.

## Overview

Any project that evolves over time — source code, documentation, configuration — accumulates a history of changes. Without a system to track that history, teams rely on manual conventions: copying files into folders named `final`, `final_v2`, `final_v2_reallyfinal`. This approach does not scale, does not support concurrent work by multiple people, and provides no reliable way to see what changed, when, or why.

Version control systems (VCS) solve this by recording every change as a discrete, identifiable revision, with metadata about who made it and when, and by providing tools to compare, merge, and revert between revisions.

## Why It Matters

Version control addresses several concrete engineering problems: it provides an audit trail (what changed, and why, is recorded in commit history rather than living only in someone's memory); it enables safe experimentation (a change can be tried, and discarded or reverted, without risk to the working codebase); it supports parallel work (multiple people can modify the same project concurrently, with tooling to reconcile their changes); and it enables accountability and traceability (each change is attributed to an author and can be traced back to the issue or requirement that motivated it).

## Core Concepts

- **Centralized VCS** (e.g., Subversion, CVS) — a single authoritative server holds the project history; clients check out working copies and must contact the server for most operations, including viewing history.
- **Distributed VCS** (e.g., Git, Mercurial) — every client holds a full copy of the project's history; there is no functional dependency on a central server for most operations.
- **Revision / commit** — a recorded snapshot or change set, uniquely identified.
- **Diff** — the computed difference between two revisions.
- **Merge** — the process of combining changes from two divergent revisions into one.
- **Conflict** — a situation where two changes to the same part of a file cannot be automatically reconciled.

## How It Works

Centralized and distributed systems differ primarily in where history is stored and how operations are executed. In a centralized system, `checkout`, `commit`, and `log` are all network operations against the server. In a distributed system such as Git, cloning a repository copies its entire history locally; from that point, `commit`, `log`, `diff`, and `branch` are local operations that require no network access. Synchronization with other copies of the repository (`push`, `pull`, `fetch`) is a separate, explicit step, not an implicit requirement of ordinary work.

This distinction is why Git supports offline work, fast local operations, and inexpensive branching — all consequences of having the full history available locally at all times.

## Commands / Syntax

Version control concepts map to Git commands covered in detail in [02-Basic-Git-Commands](../02-Basic-Git-Commands/):

```bash
git log        # view revision history
git diff       # compare revisions
git merge      # combine divergent revisions
```

Related topics: [01-What-is-Git.md](01-What-is-Git.md), [06-Git-Architecture.md](06-Git-Architecture.md)