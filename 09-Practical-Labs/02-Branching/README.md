# Lab 02 — Branching

> Goal: create a feature branch, make isolated commits, and merge it back cleanly.

## Prerequisites

- Completion of [Lab 01](../01-First-Repository/README.md), or any existing local repository with at least one commit.

## Steps

1. **Confirm your starting point**

   ```bash
   git switch main
   git log --oneline
   ```

2. **Create and switch to a feature branch**

   ```bash
   git switch -c feature/add-usage-section
   ```

3. **Make a change specific to this branch**

   ```bash
   echo -e "\n## Usage\n\nRun \`git status\` to check your repo state." >> README.md
   git add README.md
   git commit -m "docs: add usage section to README"
   ```

4. **Confirm `main` is unaffected**

   ```bash
   git switch main
   cat README.md   # the Usage section should NOT be present here
   ```

5. **Merge the feature branch into `main`**

   ```bash
   git merge feature/add-usage-section
   cat README.md   # the Usage section is now present
   ```

6. **Clean up the merged branch**

   ```bash
   git branch -d feature/add-usage-section
   ```

## Verify

- `git log --oneline --graph` shows the feature commit merged into `main`.
- `git branch` no longer lists `feature/add-usage-section`.

## What This Demonstrates

Branch isolation (changes on a branch don't affect other branches until merged) and a fast-forward merge, both covered in [03-Branches-and-Merging](../../03-Branches-and-Merging/).

## Try Next

Repeat this lab, but merge with `git merge --no-ff` instead, and compare the resulting `git log --graph` output — see [../../03-Branches-and-Merging/04-Merge.md](../../03-Branches-and-Merging/04-Merge.md) for why the graph differs.