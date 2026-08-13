# Branch Naming

> Consistent branch naming conventions communicate a branch's purpose at a glance and enable simple automation based on naming patterns.

## Overview

Git places no constraints on branch names beyond basic character restrictions. In practice, teams adopt a structured naming pattern — typically `<type>/<short-description>` — so that anyone scanning a branch list can immediately understand what each branch is for, without needing to check its commits.

## Why It Matters

On a repository with dozens of active branches, unstructured names (`test`, `new-stuff`, `johns-branch`) provide no information about purpose, status, or ownership. Structured names solve this and also enable simple automation: a CI pipeline can trigger different behavior for `hotfix/*` branches than for `feature/*` branches, purely by pattern-matching the branch name.

## Core Concepts

- **`feature/`** — new functionality being developed, not yet in production.
- **`fix/`** — a bug fix, typically for a non-urgent issue that will go through the normal PR process.
- **`hotfix/`** — an urgent fix intended to go directly into a production/release branch, often bypassing the normal feature-branch flow.
- **`release/`** — a branch cut to stabilize a specific version before release (see [../03-Branches-and-Merging/07-Branch-Strategies.md](../03-Branches-and-Merging/07-Branch-Strategies.md)).
- **`chore/`, `docs/`, `refactor/`** — maintenance, documentation-only, or structural-change branches with no functional impact.

## How It Works

The description portion of a branch name is typically kebab-case, short, and specific enough to distinguish it from other branches of the same type without requiring the full context of the associated issue — often including the issue number when one exists, which also makes it trivial to trace a branch back to its motivating task.

## Commands / Syntax

```bash
# Feature branch
git switch -c feature/csv-export

# Bug fix branch, referencing an issue number
git switch -c fix/42-null-pointer-on-logout

# Urgent hotfix branch off a release/production branch
git switch -c hotfix/23-payment-webhook-crash release/2.4

# Documentation-only branch
git switch -c docs/update-api-reference

# Chore branch (dependency bump, tooling change)
git switch -c chore/upgrade-node-20
```

**Common mistake:** using vague or personal branch names (`my-fixes`, `test2`) that provide no information to teammates and don't survive being searched or filtered months later.

Related topics: [../03-Branches-and-Merging/01-Branches.md](../03-Branches-and-Merging/01-Branches.md), [../03-Branches-and-Merging/07-Branch-Strategies.md](../03-Branches-and-Merging/07-Branch-Strategies.md)