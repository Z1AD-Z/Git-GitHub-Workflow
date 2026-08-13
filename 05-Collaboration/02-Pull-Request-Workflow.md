# Pull Request Workflow

> A full pull request workflow spans branch creation, development, opening the PR, review, addressing feedback, and merging — each with conventions that keep the process predictable.

## Overview

Opening a pull request (see [../04-GitHub/05-Pull-Requests.md](../04-GitHub/05-Pull-Requests.md)) is one step in a longer process. A complete, well-run workflow reduces friction for both the contributor and the reviewer by establishing predictable expectations at each stage — what a PR description should contain, how feedback should be addressed, and when it's ready to merge.

## Why It Matters

Poorly run PR workflows create real costs: reviewers spend time reverse-engineering what a change does and why because the description is empty; feedback threads become disorganized because there's no convention for resolving them; and merges introduce regressions because CI wasn't required to pass first. A consistent workflow removes this overhead and makes review faster and more reliable for everyone involved.

## Core Concepts

- **Small, focused PRs** — a PR that does one thing is faster to review, easier to revert if wrong, and less likely to introduce unrelated regressions than a large, multi-purpose change.
- **PR description** — should explain what changed and why, not just restate the diff; linking the relevant issue (`Closes #42`) provides additional context.
- **Draft PRs** — used to get early feedback on direction before a change is complete, without signaling it's ready for a full review.
- **Requested changes vs. approval** — a reviewer's formal verdict: "request changes" blocks merging until addressed (if enforced by branch protection); "approve" signals it's ready.
- **Required status checks** — automated CI results (tests, linting) that can be configured as mandatory before a PR is mergeable.

## How It Works

A typical workflow: create a branch from an up-to-date base ([../03-Branches-and-Merging/02-Create-Branch.md](../03-Branches-and-Merging/02-Create-Branch.md)), commit incrementally with clear messages, push and open a PR with a description of intent, wait for CI and review, address feedback with new commits (or amend/rebase, depending on team convention), and merge once approved and passing checks — using whichever merge strategy the team has standardized on ([../04-GitHub/05-Pull-Requests.md](../04-GitHub/05-Pull-Requests.md)).

## Commands / Syntax

```bash
# 1. Branch from an up-to-date base
git switch main
git pull
git switch -c feature/rate-limiting

# 2. Work and commit incrementally
git add .
git commit -m "feat(api): add per-user rate limiting"

# 3. Push and open the PR
git push -u origin feature/rate-limiting
gh pr create --fill

# 4. Address review feedback
git add .
git commit -m "refactor: extract rate limit config to constants"
git push

# 5. Merge once approved (maintainer or with permission)
gh pr merge --squash
```

Related topics: [03-Code-Review.md](03-Code-Review.md), [../06-Professional-Git-Workflow/01-Commit-Conventions.md](../06-Professional-Git-Workflow/01-Commit-Conventions.md)