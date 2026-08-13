# Lab 01 — First Repository

> Goal: initialize a repository, make your first commits, and push it to GitHub.

## Prerequisites

- Git installed and configured ([../../01-Git-Fundamentals/04-Installing-Git.md](../../01-Git-Fundamentals/04-Installing-Git.md), [../../01-Git-Fundamentals/05-Git-Configuration.md](../../01-Git-Fundamentals/05-Git-Configuration.md))
- A GitHub account

## Steps

1. **Create a local project and initialize Git**

   ```bash
   mkdir first-repo-lab && cd first-repo-lab
   git init -b main
   ```

2. **Create a file and check status**

   ```bash
   echo "# First Repo Lab" > README.md
   git status
   ```

   Confirm the file appears under "Untracked files."

3. **Stage and commit**

   ```bash
   git add README.md
   git commit -m "docs: initial commit with README"
   ```

4. **Inspect history**

   ```bash
   git log --oneline
   ```

5. **Create the repository on GitHub** (via web UI or `gh repo create first-repo-lab --public --source=. --push`), then connect it:

   ```bash
   git remote add origin https://github.com/<your-username>/first-repo-lab.git
   git push -u origin main
   ```

6. **Make a second change and push again**

   ```bash
   echo "This is a Git practice repository." >> README.md
   git add README.md
   git commit -m "docs: add description to README"
   git push
   ```

## Verify

- `git log --oneline` shows two commits.
- The repository is visible on GitHub with both commits in its history.
- `git remote -v` shows `origin` pointing to your GitHub repository.

## What This Demonstrates

The full local-to-remote lifecycle: `init` → `status` → `add` → `commit` → `remote add` → `push`, covered individually in [02-Basic-Git-Commands](../../02-Basic-Git-Commands/).