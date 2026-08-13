# Merge Conflicts

> A merge conflict occurs when Git cannot automatically reconcile changes made to the same part of a file on two different branches.

## Overview

Git's automatic merging works by comparing each branch's changes against their common ancestor and applying non-overlapping changes automatically. When both branches modify the same lines (or one branch modifies a file the other deletes), Git cannot determine which version is correct and stops, marking the affected file(s) for manual resolution.

## Why It Matters

Conflicts are not errors — they are an expected, normal part of collaborative development, and handling them confidently is a core Git skill. Panicking and running `git merge --abort` repeatedly (or worse, deleting the repository and re-cloning) avoids the problem rather than solving it. Every conflict has a deterministic resolution process.

## Core Concepts

- **Conflict markers** — the `<<<<<<<`, `=======`, and `>>>>>>>` markers Git inserts directly into a conflicted file, delimiting "our" version (current branch) from "their" version (the branch being merged in).
- **Conflicted state** — while conflicts exist, the repository is in a special mid-merge state; committing is blocked until every conflict is resolved and staged.
- **Resolution** — editing the file to the correct final content (which may be one side, the other, a combination, or something new entirely), removing the conflict markers, then staging the file.

## How It Works

When a conflict is detected, Git writes the conflicting file with both versions inline, wrapped in markers:

```
<<<<<<< HEAD
const timeout = 3000;
=======
const timeout = 5000;
>>>>>>> feature/increase-timeout
```

The developer edits the file to the intended final state, removing the markers entirely, then runs `git add` on the file to mark it as resolved. Once every conflicted file has been staged, `git commit` completes the merge with a commit that has both branches as parents.

## Commands / Syntax

```bash
# See which files are in conflict
git status

# After editing to resolve, mark as resolved
git add path/to/conflicted-file.js

# Once all conflicts are resolved, complete the merge
git commit

# Abort the merge entirely, returning to the pre-merge state
git merge --abort

# Use a visual merge tool (if configured) to resolve conflicts
git mergetool

# During a conflict, show all three versions (base, ours, theirs)
git diff --diff-filter=U   # lists remaining unmerged files
git show :1:path/to/file   # common ancestor version
git show :2:path/to/file   # "ours" version
git show :3:path/to/file   # "theirs" version
```

**Common mistake:** committing a file that still contains conflict markers because they weren't fully removed — this introduces literal `<<<<<<<` text into the codebase, which typically causes a build or syntax error.

Related topics: [04-Merge.md](04-Merge.md), [06-Rebase.md](06-Rebase.md)