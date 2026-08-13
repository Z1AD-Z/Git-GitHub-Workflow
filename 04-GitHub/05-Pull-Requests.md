# Pull Requests

> A Pull Request (PR) is a GitHub feature that proposes merging one branch into another, providing a space for review, discussion, and automated checks before the merge happens.

## Overview

A Pull Request wraps a Git operation — merging a source branch into a target branch — with a collaborative review process. Opening a PR does not merge anything immediately; it creates a proposal that others can comment on, request changes to, and approve, with the actual merge happening as an explicit final step (via the GitHub UI or CLI) once the review process concludes.

## Why It Matters

Pull Requests are the primary mechanism by which most teams enforce code review, run automated checks (tests, linters, CI — see [08-GitHub-Actions](../08-GitHub-Actions/)) before code reaches a shared branch, and maintain a discoverable history of *why* a change was made, not just what changed. This is the concept git itself does not implement — `git merge` performs the technical merge, but has no concept of review, approval, or discussion; that layer is entirely GitHub's contribution.

## Core Concepts

- **Base branch** — the branch the PR proposes merging *into* (commonly `main` or `develop`).
- **Head branch** — the branch containing the proposed changes.
- **Review** — comments, requested changes, or approvals left by reviewers on specific lines or the PR as a whole.
- **Status checks** — automated results (CI runs, linting, tests) attached to a PR, which can be configured as required before merging is allowed.
- **Draft PR** — a PR marked as not yet ready for review, useful for early feedback or visibility into in-progress work without triggering a formal review request.
- **Merge strategies** — GitHub offers three ways to complete a PR: a standard merge commit, squash-and-merge (condensing all PR commits into one), or rebase-and-merge (replaying PR commits individually onto the base branch).

## How It Works

Opening a PR compares the head branch against the base branch and displays the diff, along with the individual commits. Reviewers can comment inline on specific lines, and CI systems can run automatically against the proposed change (see [08-GitHub-Actions](../08-GitHub-Actions/)). Once approved and passing required checks, the PR is merged using one of the configured merge strategies, which performs the corresponding Git operation (`merge`, a squashed commit, or a rebase) against the base branch.

## Commands / Syntax

```bash
# Push a feature branch, then open a PR via GitHub CLI
git push -u origin feature/login
gh pr create --base main --head feature/login \
  --title "Add login flow" \
  --body "Implements email/password login. Closes #42."

# List open PRs
gh pr list

# Check out a PR locally for review
gh pr checkout 17

# Merge a PR from the CLI
gh pr merge 17 --squash
```

Related topics: [../05-Collaboration/02-Pull-Request-Workflow.md](../05-Collaboration/02-Pull-Request-Workflow.md), [../05-Collaboration/03-Code-Review.md](../05-Collaboration/03-Code-Review.md)