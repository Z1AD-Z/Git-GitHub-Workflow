# Issues

> An Issue is a trackable unit of work, bug report, or discussion item attached to a repository, independent of any specific commit.

## Overview

Issues provide a structured way to record what needs to be done, what's broken, or what's being discussed, separately from the code itself. Each Issue has a title, a description, a status (open/closed), and supports comments, labels, assignees, and linking to the pull requests that resolve it.

## Why It Matters

Without a tracking system, work items live in chat messages, emails, or someone's memory — none of which are searchable, attributable, or linked to the code that eventually addresses them. Issues create a permanent, searchable record: what problem was reported, by whom, when, and which specific commit or pull request fixed it. This traceability is valuable both for day-to-day project management and, later, for understanding why a change was made.

## Core Concepts

- **Labels** — categorization tags (`bug`, `enhancement`, `documentation`, `good first issue`) used to filter and prioritize.
- **Assignees** — the person or people responsible for resolving the issue.
- **Milestones** — a way to group issues toward a specific release or goal, with a target date.
- **Linking to Pull Requests** — a PR description containing a phrase like `Closes #42` automatically links to and closes that issue when the PR is merged.
- **Issue templates** — predefined forms (configured in `.github/ISSUE_TEMPLATE/`) that structure how bug reports or feature requests are submitted, ensuring necessary information is provided upfront.

## How It Works

Issues are stored and managed entirely by GitHub, separate from the Git object database — they do not correspond to any Git object and are not included in a `git clone`. They are, however, referenced by number (`#42`) and can be cross-linked from commit messages, pull request descriptions, and other issues, creating a connected history of *why* changes were made, not just *what* changed.

## Commands / Syntax

Issues are primarily managed through the GitHub web UI, but the GitHub CLI supports them as well:

```bash
# List open issues
gh issue list

# Create a new issue
gh issue create --title "Login fails on Safari" --body "Steps to reproduce..."

# Close an issue
gh issue close 42

# Reference an issue in a commit message (does not auto-close)
git commit -m "fix(auth): handle Safari cookie edge case, refs #42"

# Reference an issue in a PR description to auto-close it on merge
# (written in the PR description, not a git command)
# "Closes #42"
```

Related topics: [../05-Collaboration/04-Issue-Workflow.md](../05-Collaboration/04-Issue-Workflow.md), [05-Pull-Requests.md](05-Pull-Requests.md)