# Forks

> A fork is a personal copy of another user's repository, created under your own GitHub account, that remains linked to the original for the purpose of proposing changes.

## Overview

Forking solves a specific access problem: contributing to a repository normally requires write access, which most open-source maintainers do not grant to arbitrary contributors. Forking sidesteps this — anyone can fork a public repository, make changes freely in their own copy, and then propose those changes back to the original via a pull request, without ever needing write access to the source repository itself.

## Why It Matters

Forking is the mechanism that makes large-scale open-source collaboration possible: thousands of contributors can each work independently in their own copy of a project, and the maintainers retain full control over what actually merges into the original, reviewing each proposal through the pull request process. It cleanly separates "anyone can propose a change" from "only maintainers decide what's accepted."

## Core Concepts

- **Upstream** — the conventional name for a remote pointing to the original repository a fork was created from, distinct from `origin` (which points to the user's own fork).
- **Fork sync** — keeping a fork's branches up to date with changes made to the original repository after the fork was created; forks do not update automatically.
- **Cross-repository pull request** — a PR opened from a branch in a fork into a branch in the original repository, the standard mechanism for external contributions.

## How It Works

Forking creates a full copy of the repository (all branches, tags, and history) under the forking user's account, along with a recorded relationship to the original ("parent") repository that GitHub uses to simplify opening pull requests back to it. A contributor clones their own fork locally (not the original), configures the original as an `upstream` remote to pull in future updates, does their work, pushes to their fork (`origin`), and opens a PR from there into the original repository.

## Commands / Syntax

```bash
# After forking via the GitHub UI, clone your fork
git clone https://github.com/your-username/project.git
cd project

# Add the original repository as "upstream"
git remote add upstream https://github.com/original-owner/project.git

# Keep your fork's main branch up to date with upstream
git fetch upstream
git switch main
git merge upstream/main
git push origin main

# Work on a feature, then push to your own fork
git switch -c feature/fix-typo
# ... make changes, commit ...
git push -u origin feature/fix-typo

# Open a PR from your fork into the original repo (via GitHub CLI)
gh pr create --repo original-owner/project --base main --head your-username:feature/fix-typo
```

Related topics: [../04-GitHub/02-Repositories.md](../04-GitHub/02-Repositories.md), [06-Open-Source-Contribution.md](06-Open-Source-Contribution.md)