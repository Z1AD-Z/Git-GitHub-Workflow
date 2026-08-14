# Solo Developer Workflow

> A workflow appropriate for a single developer working without collaborators, where the primary goals are a usable history and a safety net against mistakes — not coordination overhead.

## Overview

When working alone, many practices designed to coordinate multiple people (pull request review, branch protection, strict branch-naming conventions) provide limited value and can be simplified. What still matters: committing in small, meaningful units, and having a recoverable history if something goes wrong.

## Why It Matters

Over-engineering process for a solo project — mandatory PRs for every change, elaborate branch naming for a codebase only one person touches — adds friction without a corresponding benefit, since there's no second person for the process to coordinate with. At the same time, dropping version control discipline entirely (working directly on `main`, one giant commit at the end) forfeits the actual value Git provides even to a single developer: the ability to isolate experiments and revert mistakes.

## Core Concepts

- **Direct commits to `main` are acceptable** — without collaborators to coordinate a stable branch for, the overhead of a full branch-per-feature workflow is often unnecessary, though still useful for larger, riskier changes.
- **Branches for anything experimental or risky** — even solo, isolating a large refactor or experimental feature in a branch preserves the ability to abandon it cleanly if it doesn't work out.
- **Commit discipline still matters** — small, well-described commits remain valuable for a solo developer's own future reference (`git log`, `git blame` six months later).
- **Push to GitHub as backup** — even without collaborators, pushing regularly protects against local machine failure and provides off-site history.

## How It Works

A practical pattern: commit directly to `main` for small, low-risk changes (a typo fix, a minor tweak); branch for anything substantial (a new feature, a risky refactor) so `main` stays in a working state throughout; push to GitHub regularly regardless of branch, both as backup and to keep a portfolio project's public history current.

## Commands / Syntax

```bash
# Small, low-risk change: commit directly
git add .
git commit -m "fix: correct off-by-one error in pagination"
git push

# Larger, riskier change: isolate in a branch
git switch -c feature/rewrite-data-layer
# ... work over several sessions, committing incrementally ...
git switch main
git merge feature/rewrite-data-layer
git push
```

Related topics: [../03-Branches-and-Merging/07-Branch-Strategies.md](../03-Branches-and-Merging/07-Branch-Strategies.md), [02-Student-Project.md](02-Student-Project.md)