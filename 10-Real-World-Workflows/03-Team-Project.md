# Team Project Workflow

> A workflow for multiple developers working concurrently on the same codebase, built around branch protection, mandatory review, and CI enforcement.

## Overview

Once more than one person works on a shared codebase, informal conventions ("just be careful") stop being sufficient — conflicting changes, regressions from unreviewed code, and unclear ownership become real, recurring risks. A team workflow makes coordination explicit and, where possible, enforced by tooling rather than relying purely on individual discipline.

## Why It Matters

The cost of a team not having an explicit workflow shows up gradually: `main` becomes unstable because someone pushed directly and broke the build; a bug ships because a risky change wasn't reviewed; two developers unknowingly duplicate work because there's no visibility into what's in progress. A defined, enforced workflow — combining the branch strategy, PR process, and CI practices covered throughout this repository — prevents each of these specific failure modes.

## Core Concepts

- **Protected `main`** — direct pushes disabled; all changes go through pull requests (see [../05-Collaboration/05-Working-with-Teams.md](../05-Collaboration/05-Working-with-Teams.md)).
- **Required review** — at least one approval required before merging, distributing code knowledge and catching issues before they reach shared history.
- **Required CI checks** — automated tests and linting must pass before a PR is mergeable (see [../08-GitHub-Actions/06-CI-CD-Basics.md](../08-GitHub-Actions/06-CI-CD-Basics.md)).
- **Consistent branch strategy** — typically GitHub Flow for continuously deployed products, or Git Flow for products with scheduled releases (see [../03-Branches-and-Merging/07-Branch-Strategies.md](../03-Branches-and-Merging/07-Branch-Strategies.md)).
- **Standup-visible work** — short-lived branches and small PRs keep in-progress work visible and reviewable, rather than large, long-running branches that diverge significantly before anyone else sees them.

## How It Works

A typical team day: each developer pulls the latest `main`, branches for their specific task, commits incrementally, opens a PR early (often as a draft) for visibility, requests review once ready, addresses feedback, and merges once approved and CI passes — after which the branch is deleted and the next task begins from an updated `main`. Standups or async status updates reference open PRs and issues directly rather than duplicating that information verbally.

## Commands / Syntax

```bash
# Start of task
git switch main
git pull
git switch -c feature/checkout-validation

# Early visibility (optional draft PR)
git push -u origin feature/checkout-validation
gh pr create --draft --title "WIP: checkout validation"

# Once ready for review
gh pr ready
gh pr edit --title "feat(checkout): add client-side validation"

# After approval + passing CI
gh pr merge --squash --delete-branch

# Start next task from updated main
git switch main
git pull
```

Related topics: [../05-Collaboration/05-Working-with-Teams.md](../05-Collaboration/05-Working-with-Teams.md), [../06-Professional-Git-Workflow/07-Git-Workflow.md](../06-Professional-Git-Workflow/07-Git-Workflow.md)