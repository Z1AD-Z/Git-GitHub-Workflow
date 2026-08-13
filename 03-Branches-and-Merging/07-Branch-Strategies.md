# Branch Strategies

> A branching strategy is a team-wide convention for how branches are created, named, and merged, chosen to match a project's release process and team size.

## Overview

Git itself imposes no rules on how branches should be used — it provides the mechanism, not the policy. Teams adopt explicit branching strategies so that everyone follows the same conventions for where new work starts, how it's reviewed, and when it's released, rather than improvising per-feature.

## Why It Matters

Without an agreed strategy, branch structure tends to become inconsistent and confusing as a team grows: some people branch from `main`, others from a stale local copy; some merge directly, others go through review; releases become unpredictable because there's no consistent point representing "what's actually in production." A defined strategy makes the relationship between branches, releases, and deployments predictable and auditable.

## Core Concepts

- **Git Flow** — a strategy with dedicated long-lived branches for `main` (production), `develop` (integration), plus short-lived `feature/`, `release/`, and `hotfix/` branches. Well suited to projects with scheduled, versioned releases.
- **GitHub Flow** — a simpler strategy: `main` is always deployable, all work happens on short-lived feature branches merged directly into `main` via pull request, and deployment happens continuously from `main`. Well suited to web applications with continuous deployment.
- **Trunk-Based Development** — an even more minimal strategy: everyone commits frequently, directly or via very short-lived branches, to a single trunk (`main`); feature flags are used to hide incomplete work rather than long-lived branches.
- **Release branches** — branches cut specifically to stabilize a release (e.g., `release/2.4.0`), allowing bug fixes for that version while `main` continues to receive new feature work.

## How It Works

The choice of strategy is driven primarily by release cadence and team size. Git Flow's structure suits products with distinct, versioned releases (e.g., desktop software, mobile apps with app-store review cycles) because it provides a clear place to stabilize a release without blocking ongoing development. GitHub Flow suits continuously deployed services, where every merge to `main` can go live, so there's no need for a separate long-lived integration branch. Trunk-based development suits large teams that prioritize avoiding long-lived branches and the large, painful merges they eventually produce.

## Commands / Syntax

```bash
# GitHub Flow example
git switch -c feature/user-avatar main
# ... work, commit ...
git push -u origin feature/user-avatar
# open a pull request into main, review, merge

# Git Flow example (feature branch off develop)
git switch -c feature/payment-retry develop
# ... work, commit ...
git switch develop
git merge --no-ff feature/payment-retry

# Release branch example
git switch -c release/2.4.0 develop
# stabilize: bug fixes only, no new features
git switch main
git merge --no-ff release/2.4.0
git tag v2.4.0
```

Related topics: [../05-Collaboration/02-Pull-Request-Workflow.md](../05-Collaboration/02-Pull-Request-Workflow.md), [../06-Professional-Git-Workflow/07-Git-Workflow.md](../06-Professional-Git-Workflow/07-Git-Workflow.md), [../10-Real-World-Workflows/03-Team-Project.md](../10-Real-World-Workflows/03-Team-Project.md)