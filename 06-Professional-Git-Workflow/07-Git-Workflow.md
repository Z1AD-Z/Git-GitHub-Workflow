# Git Workflow (Putting It Together)

> A project's overall Git workflow is the combination of branching strategy, commit conventions, PR process, and release workflow into one consistent, documented practice.

## Overview

The preceding documents in this section each address one piece of professional Git practice in isolation: how commits are written, how branches are named, how releases are versioned. A working Git workflow is what results when these pieces are combined into a single, coherent, and — critically — documented process that every contributor follows the same way.

## Why It Matters

Each individual convention (commit format, branch naming, release steps) provides limited value on its own; the benefit compounds when they're applied consistently together. A project with disciplined commits but no defined branch strategy still suffers from unpredictable merges. A project with a clear branch strategy but no commit conventions still can't generate a reliable changelog. Treating these as one integrated workflow, rather than independent habits, is what makes a repository's history genuinely useful as a long-term record.

## Core Concepts

- **Documented workflow** — the specific combination of practices a project follows should be written down (typically in `CONTRIBUTING.md`), not left as tribal knowledge.
- **Consistency over "correctness"** — there is no single objectively best branching strategy or commit format; the value comes primarily from every contributor following the same one, not from which specific one was chosen.
- **Enforcement** — conventions that matter (protected branches, required status checks, commit linting) should be enforced by tooling where possible, rather than relying purely on individual discipline.

## How It Works

A complete, integrated workflow for a small-to-medium team might look like this end-to-end: branches follow the naming conventions in [03-Branch-Naming.md](03-Branch-Naming.md), created from an up-to-date `main`; commits follow [Conventional Commits](02-Conventional-Commits.md); work is proposed via pull request following [../05-Collaboration/02-Pull-Request-Workflow.md](../05-Collaboration/02-Pull-Request-Workflow.md), requiring at least one approval and passing CI (branch protection enforces this); merged PRs use squash-merge to keep `main`'s history clean and directly mappable to Conventional Commit types; releases are cut from `main` following [06-Release-Workflow.md](06-Release-Workflow.md), with version and changelog derived automatically from that same commit history.

## Commands / Syntax

```bash
# The full loop, in sequence
git switch main && git pull
git switch -c feat/user-notifications

# ... work ...
git add -p
git commit -m "feat(notifications): add in-app notification center"

git push -u origin feat/user-notifications
gh pr create --fill

# after approval and passing CI
gh pr merge --squash

# release, once enough merged features/fixes warrant it
npm version minor -m "chore(release): %s"
git push --follow-tags
gh release create --generate-notes
```

Related topics: [../03-Branches-and-Merging/07-Branch-Strategies.md](../03-Branches-and-Merging/07-Branch-Strategies.md), [../10-Real-World-Workflows](../10-Real-World-Workflows/)