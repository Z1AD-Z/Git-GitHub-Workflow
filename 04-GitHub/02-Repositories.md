# Repositories

> A GitHub repository is a hosted copy of a Git repository, combined with settings, access control, and the metadata for GitHub's collaboration features.

## Overview

Creating a repository on GitHub provisions a remote Git repository along with a dedicated URL, a web interface for browsing its contents and history, and a set of configurable features (Issues, Actions, branch protection, and more) scoped to that project.

## Why It Matters

The choice between a public and private repository, and how access is granted, has direct consequences: public repositories are visible to anyone and are the norm for open-source projects (and for portfolio projects intended to be reviewed by others — see the intent of this repository); private repositories restrict visibility to explicitly granted collaborators, appropriate for proprietary code or work in progress not ready for public review.

## Core Concepts

- **Visibility** — public (visible to anyone) or private (visible only to explicitly granted collaborators/teams).
- **Collaborators** — individual GitHub accounts granted direct access to a repository, with configurable permission levels (read, write, admin).
- **Fork** — a personal copy of someone else's repository under your own account, used to propose changes without requiring direct write access (see [../05-Collaboration/01-Forks.md](../05-Collaboration/01-Forks.md)).
- **Branch protection rules** — repository settings that restrict actions on specific branches (e.g., requiring PR review before merging into `main`, blocking force pushes).
- **Topics** — searchable tags attached to a repository to improve discoverability.

## How It Works

A new GitHub repository can be created empty (via the web UI or `gh repo create`) and then connected to a local repository as a remote, or created directly from an existing local repository by pushing to it after adding it as a remote. Repository settings (visibility, branch protection, default branch, collaborators) are stored and enforced by GitHub itself, layered on top of the underlying Git data — they affect what operations are permitted, not how Git's own commands function.

## Commands / Syntax

```bash
# Connect an existing local repository to a new GitHub repository
git remote add origin https://github.com/username/repo-name.git
git push -u origin main

# Clone an existing GitHub repository
git clone https://github.com/username/repo-name.git

# Using the GitHub CLI to create and push in one step
gh repo create repo-name --private --source=. --remote=origin --push

# Change a remote's URL (e.g., switching from HTTPS to SSH)
git remote set-url origin git@github.com:username/repo-name.git
```

**Common mistake:** initializing a repository on GitHub with a README and then immediately trying to push a separately initialized local repository — the histories are unrelated and the push will be rejected; either pull first with `--allow-unrelated-histories` or start the GitHub repository empty.

Related topics: [01-GitHub-Overview.md](01-GitHub-Overview.md), [../05-Collaboration/01-Forks.md](../05-Collaboration/01-Forks.md)