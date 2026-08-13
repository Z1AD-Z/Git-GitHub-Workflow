# GitHub Overview

> GitHub is a web-based platform for hosting Git repositories, adding collaboration, review, automation, and project-management tooling around them.

## Overview

GitHub hosts the same repositories Git manages locally, but adds a layer of features that Git itself does not provide: a web interface for browsing code and history, Issues for tracking bugs and tasks, Pull Requests for reviewing and merging changes, Actions for automation (CI/CD), and Pages for static site hosting, among others.

## Why It Matters

Git provides the mechanics of version control; GitHub provides the social and organizational layer that makes version control useful at team and community scale. Without a platform like GitHub, coordinating contributions from multiple people would require manually exchanging patches or managing a shared server with no review tooling — the workflow the Linux kernel actually used before hosting platforms existed. GitHub's tooling (particularly Pull Requests and code review) is what most modern teams mean when they refer to "the Git workflow."

## Core Concepts

- **Repository** — a project hosted on GitHub, corresponding directly to a Git repository, with an added web UI, settings, and metadata.
- **Organization** — a shared account that owns repositories collectively, with configurable team-based access control, used by companies and open-source projects.
- **Issue** — a tracked unit of work, bug report, or discussion, independent of any specific commit or branch.
- **Pull Request (PR)** — a GitHub-specific proposal to merge one branch into another, with a review and discussion interface layered on top of the underlying `git merge`.
- **Actions** — GitHub's built-in CI/CD system, running automated workflows in response to repository events.

## How It Works

Every GitHub feature is either a thin layer around standard Git operations (Pull Requests wrap `git merge`; branch protection rules restrict `git push`) or a separate system that references Git objects by their commit hash (Issues, Actions runs, and code review comments are stored in GitHub's own database and linked to specific commits or lines of code). This means the underlying repository remains fully portable — cloneable, migratable to another host — even though GitHub-specific metadata (Issues, PR discussions) does not migrate automatically.

## Commands / Syntax

Most GitHub-specific interactions happen through the web UI or the GitHub CLI (`gh`), rather than through `git` itself:

```bash
# GitHub CLI — authenticate
gh auth login

# Create a repository from the command line
gh repo create my-project --public --source=. --push

# Create a pull request from the command line
gh pr create --base main --head feature/login --title "Add login flow"

# View repository details
gh repo view
```

Related topics: [../01-Git-Fundamentals/02-Git-vs-GitHub.md](../01-Git-Fundamentals/02-Git-vs-GitHub.md), [02-Repositories.md](02-Repositories.md)