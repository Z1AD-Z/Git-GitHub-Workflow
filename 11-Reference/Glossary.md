# Glossary

Terms used throughout this repository, defined concisely. See the linked document for full explanation.

**Annotated tag** — a tag stored as a full Git object with its own author, date, message, and optional signature. See [04-GitHub/08-Tags.md](../04-GitHub/08-Tags.md).

**Blob** — a Git object storing raw file content, with no filename or metadata attached. See [01-Git-Fundamentals/06-Git-Architecture.md](../01-Git-Fundamentals/06-Git-Architecture.md).

**Branch** — a movable pointer to a commit, representing an independent line of development. See [03-Branches-and-Merging/01-Branches.md](../03-Branches-and-Merging/01-Branches.md).

**Branch protection rule** — a GitHub setting restricting actions (direct pushes, force pushes, merging without review) on a specific branch. See [05-Collaboration/05-Working-with-Teams.md](../05-Collaboration/05-Working-with-Teams.md).

**Cherry-pick** — applying the changes from a single commit onto a different branch as a new commit. See [07-Advanced-Git/04-git-cherry-pick.md](../07-Advanced-Git/04-git-cherry-pick.md).

**Clone** — creating a local copy of a repository, including its full history, from a remote source. See [02-Basic-Git-Commands/02-git-clone.md](../02-Basic-Git-Commands/02-git-clone.md).

**Commit** — a recorded snapshot of the repository at a point in time, with metadata and a reference to its parent commit(s). See [02-Basic-Git-Commands/05-git-commit.md](../02-Basic-Git-Commands/05-git-commit.md).

**Conflict** — a state where Git cannot automatically reconcile changes to the same part of a file from two branches. See [03-Branches-and-Merging/05-Merge-Conflicts.md](../03-Branches-and-Merging/05-Merge-Conflicts.md).

**Conventional Commits** — a formal specification structuring commit messages with a type prefix (`feat`, `fix`, etc.) for tooling automation. See [06-Professional-Git-Workflow/02-Conventional-Commits.md](../06-Professional-Git-Workflow/02-Conventional-Commits.md).

**Detached HEAD** — a state where `HEAD` points directly at a commit rather than a branch; new commits made here aren't attached to any branch. See [03-Branches-and-Merging/03-Switch-Branch.md](../03-Branches-and-Merging/03-Switch-Branch.md).

**Fast-forward** — a merge where the target branch has no independent commits, so its pointer simply advances to match the source. See [03-Branches-and-Merging/04-Merge.md](../03-Branches-and-Merging/04-Merge.md).

**Fetch** — downloading commits and refs from a remote without integrating them into the local branch. See [02-Basic-Git-Commands/10-git-fetch.md](../02-Basic-Git-Commands/10-git-fetch.md).

**Fork** — a personal copy of another user's repository under your own account, used to propose changes without direct write access. See [05-Collaboration/01-Forks.md](../05-Collaboration/01-Forks.md).

**HEAD** — a reference to the currently checked-out branch or commit. See [03-Branches-and-Merging/01-Branches.md](../03-Branches-and-Merging/01-Branches.md).

**Issue** — a trackable unit of work, bug report, or discussion item on GitHub, independent of any specific commit. See [04-GitHub/04-Issues.md](../04-GitHub/04-Issues.md).

**Merge** — integrating changes from one branch into another. See [03-Branches-and-Merging/04-Merge.md](../03-Branches-and-Merging/04-Merge.md).

**Origin** — the conventional name for the remote a repository was cloned from. See [01-Git-Fundamentals/02-Git-vs-GitHub.md](../01-Git-Fundamentals/02-Git-vs-GitHub.md).

**Pull Request (PR)** — a GitHub feature proposing to merge one branch into another, with review and discussion. See [04-GitHub/05-Pull-Requests.md](../04-GitHub/05-Pull-Requests.md).

**Rebase** — replaying a branch's commits onto a new base, producing linear history instead of a merge commit. See [03-Branches-and-Merging/06-Rebase.md](../03-Branches-and-Merging/06-Rebase.md).

**Reflog** — a local log of every position `HEAD` has pointed to, used to recover otherwise-unreachable commits. See [07-Advanced-Git/05-git-reflog.md](../07-Advanced-Git/05-git-reflog.md).

**Remote** — a named reference to another copy of a repository, typically hosted (e.g., on GitHub). See [01-Git-Fundamentals/02-Git-vs-GitHub.md](../01-Git-Fundamentals/02-Git-vs-GitHub.md).

**Remote-tracking branch** — a local reference (e.g., `origin/main`) mirroring the state of a branch on a remote as of the last fetch. See [02-Basic-Git-Commands/02-git-clone.md](../02-Basic-Git-Commands/02-git-clone.md).

**Reset** — moving the current branch pointer to a specified commit, with configurable effects on the staging area and working directory. See [07-Advanced-Git/02-git-reset.md](../07-Advanced-Git/02-git-reset.md).

**Revert** — creating a new commit that undoes the changes introduced by a previous commit, without altering existing history. See [07-Advanced-Git/03-git-revert.md](../07-Advanced-Git/03-git-revert.md).

**SemVer (Semantic Versioning)** — a version numbering convention (MAJOR.MINOR.PATCH) communicating the nature of changes between releases. See [06-Professional-Git-Workflow/05-Semantic-Versioning.md](../06-Professional-Git-Workflow/05-Semantic-Versioning.md).

**Stash** — temporarily shelving uncommitted changes to restore a clean working directory. See [07-Advanced-Git/01-git-stash.md](../07-Advanced-Git/01-git-stash.md).

**Staging area (index)** — an intermediate snapshot between the working directory and the repository, built with `git add`. See [02-Basic-Git-Commands/04-git-add.md](../02-Basic-Git-Commands/04-git-add.md).

**Tag** — a fixed, named pointer to a specific commit, typically used to mark releases. See [04-GitHub/08-Tags.md](../04-GitHub/08-Tags.md).

**Tree** — a Git object representing a directory listing, mapping names to blobs or other trees. See [01-Git-Fundamentals/06-Git-Architecture.md](../01-Git-Fundamentals/06-Git-Architecture.md).

**Upstream** — the conventional name for a remote pointing to the original repository a fork was created from. See [05-Collaboration/01-Forks.md](../05-Collaboration/01-Forks.md).

**Working directory** — the actual files on disk, as distinct from the staging area or committed history. See [01-Git-Fundamentals/06-Git-Architecture.md](../01-Git-Fundamentals/06-Git-Architecture.md).