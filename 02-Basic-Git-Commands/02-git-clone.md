# git clone

> Creates a local copy of an existing repository, including its full history, and configures it to track the source as a remote.

## Overview

`git clone` is how work typically begins on an existing project. Unlike `git init`, which creates an empty repository, `clone` downloads every commit, branch, and tag from the source repository and sets up a `remote` named `origin` pointing back to it.

## Why It Matters

Cloning, rather than manually downloading a zip of the source, preserves the entire commit history — authorship, timestamps, branch structure — which is what makes collaboration, blame tracking, and `git log` meaningful. It also automatically configures the connection needed to `push` and `pull` future changes.

## Core Concepts

- **origin** — the default name Git assigns to the remote a repository was cloned from. It is a convention, not a requirement; the remote could be renamed.
- **Remote-tracking branches** — after cloning, local references like `origin/main` are created to track the state of branches on the remote, distinct from local branches like `main`.
- **Shallow clone** (`--depth`) — a clone that fetches only a limited amount of history, useful for large repositories where full history isn't needed (e.g., CI pipelines).

## How It Works

`git clone <url>` connects to the remote repository over HTTPS or SSH, transfers all objects (commits, trees, blobs) via Git's packfile protocol, creates a working directory with the default branch checked out, and configures `origin` as a remote with fetch/push URLs pointing at the source. Local branches are not automatically created for every remote branch — only the default branch is checked out locally; other branches exist as remote-tracking references until explicitly checked out.

## Commands / Syntax

```bash
# Clone via HTTPS
git clone https://github.com/user/repo.git

# Clone via SSH (requires an SSH key configured with the host)
git clone git@github.com:user/repo.git

# Clone into a specific directory name
git clone https://github.com/user/repo.git my-folder

# Shallow clone (last 1 commit only — faster, smaller)
git clone --depth 1 https://github.com/user/repo.git

# Clone a specific branch only
git clone -b develop --single-branch https://github.com/user/repo.git
```

**Common mistake:** cloning with HTTPS and later being unexpectedly prompted for a username/password on every push, instead of using a credential manager or switching to SSH — see [../04-GitHub/02-Repositories.md](../04-GitHub/02-Repositories.md).

Related topics: [01-git-init.md](01-git-init.md), [09-git-pull.md](09-git-pull.md)