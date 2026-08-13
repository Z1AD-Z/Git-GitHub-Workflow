# Git vs GitHub

> Git is the version control tool; GitHub is a hosting platform and collaboration layer built on top of it.

## Overview

Git and GitHub are frequently conflated because most developers encounter them together, but they are separate things maintained by different organizations. Git is open-source software created in 2005, installed locally, and usable entirely without any hosting provider. GitHub is a commercial platform (founded 2008, owned by Microsoft since 2018) that hosts Git repositories remotely and adds features Git itself does not provide: a web interface, issue tracking, pull requests, code review tooling, CI/CD (GitHub Actions), and project management boards.

Git does not require GitHub. You can use Git entirely on a local machine, or push to a private server, or use a competing platform such as GitLab or Bitbucket — all of which are also "just" hosting layers on top of the same underlying Git protocol.

## Why It Matters

Understanding the boundary matters because it clarifies what each tool is responsible for, and it prevents confusion when troubleshooting. A merge conflict is a Git problem, resolved with Git commands, regardless of which platform hosts the repository. A pull request, by contrast, is a GitHub-specific concept (GitLab calls the equivalent a "merge request") — it does not exist in Git's own command set at all; it is a GitHub feature that wraps a Git operation (merging one branch into another) with a review workflow.

This distinction also explains portability: because the underlying data is standard Git, a repository can be migrated from GitHub to GitLab, or self-hosted, without losing any commit history.

## Core Concepts

- **Git** — the version control system: commands, the object model, branching, merging, all executed locally.
- **GitHub** — a remote hosting platform for Git repositories, plus a set of collaboration features layered on top (Issues, Pull Requests, Actions, Pages, Discussions).
- **Remote** — a Git concept: a named reference to another copy of a repository (often, but not necessarily, hosted on GitHub).
- **origin** — the conventional name for the default remote a repository was cloned from.

## How It Works

When you run `git clone`, Git downloads the repository's full history over HTTPS or SSH using the Git wire protocol — a protocol that predates GitHub and is implemented by every major hosting provider. GitHub's role is to store that repository, expose it over that protocol, and provide a web UI and API around it. Commands like `git push` and `git pull` communicate with GitHub using this same protocol; GitHub does not intercept or modify Git's own operations.

Features layered on top — Issues, Pull Requests, Actions — are implemented as data GitHub stores separately from the Git history itself (in GitHub's own database), referencing commits and branches by their Git identifiers.

## Commands / Syntax

```bash
# Git operations work identically regardless of host
git remote -v                        # view configured remotes
git remote add origin <url>          # link a local repo to a GitHub repo
git push origin main                 # push to GitHub (or any Git host)
git pull origin main                 # pull from GitHub (or any Git host)
```

Related topics: [01-What-is-Git.md](01-What-is-Git.md), [../04-GitHub/01-GitHub-Overview.md](../04-GitHub/01-GitHub-Overview.md)