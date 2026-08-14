# Lab 05 — Collaboration (Fork Workflow)

> Goal: practice contributing to a repository you don't have write access to, via the fork-and-pull-request model.

## Prerequisites

- A GitHub account
- A public repository to practice on — you can use a friend's repository, a purpose-made practice repository, or fork this very repository, `Git-GitHub-Workflow`, to try correcting or extending a document.

## Steps

1. **Fork the target repository** via the GitHub web UI ("Fork" button), or via CLI:

   ```bash
   gh repo fork <owner>/<repo> --clone
   cd <repo>
   ```

2. **Confirm your remotes**

   ```bash
   git remote -v
   # origin    -> your fork
   # upstream  -> the original repository (set automatically by `gh repo fork`)
   ```

   If `upstream` wasn't set automatically:
   ```bash
   git remote add upstream https://github.com/<original-owner>/<repo>.git
   ```

3. **Sync your fork's `main` with upstream before starting work**

   ```bash
   git fetch upstream
   git switch main
   git merge upstream/main
   git push origin main
   ```

4. **Create a branch and make a small, focused change**

   ```bash
   git switch -c fix/typo-in-readme
   # ... make an edit ...
   git add .
   git commit -m "docs: fix typo in README"
   ```

5. **Push to your fork**

   ```bash
   git push -u origin fix/typo-in-readme
   ```

6. **Open a pull request from your fork into the original repository**

   ```bash
   gh pr create --repo <original-owner>/<repo> \
     --base main --head <your-username>:fix/typo-in-readme \
     --title "docs: fix typo in README"
   ```

## Verify

- The PR appears on the original repository, showing your fork as the source.
- The PR diff contains only your intended, focused change.

## What This Demonstrates

The fork-based contribution model from [../../05-Collaboration/01-Forks.md](../../05-Collaboration/01-Forks.md) and [../../05-Collaboration/06-Open-Source-Contribution.md](../../05-Collaboration/06-Open-Source-Contribution.md) — the standard mechanism for contributing without direct write access.