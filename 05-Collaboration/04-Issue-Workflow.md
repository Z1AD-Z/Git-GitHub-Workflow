# Issue Workflow

> A consistent issue workflow defines how work items move from reported, to triaged, to in progress, to resolved — and how that progression is reflected in labels and linked commits.

## Overview

Issues (see [../04-GitHub/04-Issues.md](../04-GitHub/04-Issues.md)) are only as useful as the discipline applied to managing them. A defined workflow specifies what happens to an issue at each stage: how it's triaged when opened, how it's assigned, how progress is tracked, and how it's confirmed closed.

## Why It Matters

Without a workflow, issue trackers accumulate stale, duplicate, or unclear items over time, making them less useful as a source of truth for what actually needs attention. A defined triage process — labeling by type and priority soon after an issue is opened — keeps the tracker actionable and lets contributors (especially new ones, via `good first issue` labels) find appropriate work.

## Core Concepts

- **Triage** — the initial review of a new issue: confirming it's valid, labeling it appropriately, and assessing priority.
- **Labels** — categorize issues by type (`bug`, `feature`, `documentation`), priority (`priority:high`), or status (`needs-info`, `blocked`).
- **Linking commits to issues** — referencing an issue number in a commit message or PR description creates a traceable link between the reported problem and the code that addressed it.
- **Stale issue management** — automated or manual closing of issues that have gone inactive without resolution, keeping the tracker current.

## How It Works

A typical lifecycle: an issue is opened (by a user, contributor, or maintainer) → triaged and labeled → optionally assigned or picked up by a contributor → addressed via a linked pull request → automatically closed when that PR merges (if the PR description contains a closing keyword) → optionally reopened if the fix is later found incomplete.

## Commands / Syntax

```bash
# Reference an issue in a commit without closing it
git commit -m "fix(auth): correct token expiry check, refs #58"

# In a PR description (not a git command), auto-close on merge:
# "Fixes #58" / "Closes #58" / "Resolves #58"

# Using the GitHub CLI to triage
gh issue edit 58 --add-label "bug,priority:high"
gh issue edit 58 --add-assignee your-username

# Close an issue manually with a comment
gh issue close 58 --comment "Fixed in #61"

# Reopen an issue
gh issue reopen 58
```

Related topics: [../04-GitHub/04-Issues.md](../04-GitHub/04-Issues.md), [02-Pull-Request-Workflow.md](02-Pull-Request-Workflow.md)