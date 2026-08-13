# Lab 03 — Merge Conflict

> Goal: deliberately create a merge conflict, then resolve it manually.

## Prerequisites

- Completion of [Lab 02](../02-Branching/README.md), or any repository with a `README.md` on `main`.

## Steps

1. **Create two branches from the same starting point**

   ```bash
   git switch main
   git switch -c branch-a
   git switch main
   git switch -c branch-b
   ```

2. **Make a conflicting change on `branch-a`**

   ```bash
   git switch branch-a
   ```

   Edit the first line of `README.md` to:
   ```
   # Merge Conflict Lab (Branch A Version)
   ```

   ```bash
   git add README.md
   git commit -m "docs: update title from branch-a"
   ```

3. **Make a conflicting change on `branch-b`**

   ```bash
   git switch branch-b
   ```

   Edit the same first line of `README.md` to:
   ```
   # Merge Conflict Lab (Branch B Version)
   ```

   ```bash
   git add README.md
   git commit -m "docs: update title from branch-b"
   ```

4. **Merge `branch-a` into `main`, then attempt to merge `branch-b`**

   ```bash
   git switch main
   git merge branch-a       # succeeds, fast-forward or clean merge
   git merge branch-b       # CONFLICT
   ```

5. **Inspect the conflict**

   ```bash
   git status
   cat README.md
   ```

   You'll see conflict markers:
   ```
   <<<<<<< HEAD
   # Merge Conflict Lab (Branch A Version)
   =======
   # Merge Conflict Lab (Branch B Version)
   >>>>>>> branch-b
   ```

6. **Resolve manually** — edit the file to the intended final content, e.g.:
   ```
   # Merge Conflict Lab
   ```
   Remove all conflict markers entirely.

7. **Stage and complete the merge**

   ```bash
   git add README.md
   git commit
   ```

## Verify

- `git status` shows a clean working tree.
- `README.md` contains no conflict markers.
- `git log --oneline --graph` shows a merge commit with two parents.

## What This Demonstrates

The full conflict lifecycle described in [../../03-Branches-and-Merging/05-Merge-Conflicts.md](../../03-Branches-and-Merging/05-Merge-Conflicts.md): detection, markers, manual resolution, and completing the merge.