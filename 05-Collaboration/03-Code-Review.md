# Code Review

> Code review is the practice of having another person examine a proposed change before it merges, checking for correctness, clarity, and consistency with the rest of the codebase.

## Overview

On GitHub, code review happens within a pull request: reviewers read the diff, leave inline comments on specific lines, and record an overall verdict (comment, approve, or request changes). The goal is to catch issues — bugs, unclear logic, missed edge cases, inconsistent style — before they become part of the shared history, rather than after.

## Why It Matters

A second set of eyes catches problems the original author, having been immersed in the change, is likely to miss: an edge case not considered, a naming choice that's unclear to anyone else, an approach that conflicts with a convention elsewhere in the codebase. Beyond defect prevention, review distributes knowledge of the codebase across the team, rather than concentrating it in whoever wrote a given piece of code.

## Core Concepts

- **Inline comments** — feedback attached to a specific line or range of lines in the diff, keeping context tight.
- **Review verdicts** — *Comment* (feedback without blocking), *Approve* (ready to merge), *Request changes* (blocks merging, in repositories with branch protection requiring resolution).
- **Suggested changes** — a GitHub feature allowing a reviewer to propose an exact code replacement inline, which the author can accept with one click, applying it as a new commit.
- **Nitpick vs. blocking feedback** — a convention (often marked explicitly, e.g., "nit:") distinguishing minor stylistic preferences from feedback that must be addressed before merging.

## How It Works

When a reviewer opens a PR, GitHub displays the diff between the base and head branches. Comments left on specific lines are tied to that exact position in the diff and update contextually if the code around them changes in later commits. Once a reviewer submits their review with a verdict, the PR reflects that status; if branch protection requires approval, the merge button remains disabled until the required verdicts are met.

## Commands / Syntax

Review actions are primarily performed through the GitHub web UI, but the CLI supports the core actions:

```bash
# Check out a PR locally to test changes before reviewing
gh pr checkout 23

# Submit a review from the CLI
gh pr review 23 --approve --body "LGTM, nice use of the existing retry helper."
gh pr review 23 --request-changes --body "See inline comments on error handling."
gh pr review 23 --comment --body "Looks reasonable, one clarifying question inline."

# View existing review comments on a PR
gh pr view 23 --comments
```

Related topics: [02-Pull-Request-Workflow.md](02-Pull-Request-Workflow.md), [../04-GitHub/05-Pull-Requests.md](../04-GitHub/05-Pull-Requests.md)