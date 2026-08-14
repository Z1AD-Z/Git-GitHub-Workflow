# Student Project Workflow

> A workflow suited to academic projects, where the priorities are demonstrating understanding, maintaining a clean and legible history, and meeting deadlines tied to specific commits or tags.

## Overview

Student projects — coursework, capstones, portfolio repositories like this one — have a distinct audience: instructors, academic supervisors, or admissions reviewers, who often evaluate the process (the history, the documentation, the commit discipline) alongside the final product. This changes what "good practice" emphasizes compared to a purely internal solo project.

## Why It Matters

A repository history full of vague commits ("update," "fix," "asdf") undermines a project's credibility even if the final code is solid, because it's the most visible evidence of process available to a reviewer without deep code review. Conversely, a legible history — meaningful commits, a clear README, sensible structure — communicates competence independently of the subject matter itself, which matters when a reviewer has limited time per project.

## Core Concepts

- **Commit history as evidence of process** — unlike a professional project where history is mainly a working tool, in an academic context it's also a visible artifact, worth the extra care that [Commit Conventions](../06-Professional-Git-Workflow/01-Commit-Conventions.md) describe.
- **Deadline tagging** — using Git tags to mark exactly what was submitted for a given deadline, providing an unambiguous, timestamped record independent of any later changes.
- **README as the reviewer's entry point** — for a project a reviewer may only skim, the README ([../04-GitHub/03-README.md](../04-GitHub/03-README.md)) carries disproportionate weight.
- **Group coursework** — when a project involves multiple students, GitHub's PR and review workflow (see [../05-Collaboration](../05-Collaboration/)) doubles as a natural way to demonstrate each member's individual contribution, which instructors can verify via commit history.

## How It Works

A practical pattern: maintain a clear, updated README throughout the project rather than writing it only at the end; commit incrementally with descriptive messages reflecting actual progress, not batched at the last minute; tag the exact commit submitted for each deadline; if working in a group, use branches and pull requests per member/feature so contribution is individually attributable in the history.

## Commands / Syntax

```bash
# Tag the exact commit submitted for a deadline
git tag -a submission-milestone-2 -m "Submission for Milestone 2, Nov 14"
git push origin submission-milestone-2

# Group project: each member's work reviewed via PR before merging
git switch -c feature/database-schema
# ... work, commit ...
git push -u origin feature/database-schema
gh pr create --title "Add database schema" --body "Implements the schema described in Section 3 of the proposal."
```

Related topics: [../04-GitHub/03-README.md](../04-GitHub/03-README.md), [../06-Professional-Git-Workflow/01-Commit-Conventions.md](../06-Professional-Git-Workflow/01-Commit-Conventions.md)