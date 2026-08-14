# Open Source Project Workflow

> A workflow for projects accepting contributions from an unbounded, largely unknown set of external contributors, prioritizing clear documentation and low-friction onboarding.

## Overview

An open-source project's workflow must account for contributors who have no prior context, no direct communication channel beyond GitHub itself, and no existing relationship with the maintainers. This shifts the emphasis toward documentation (so contributors can self-serve answers) and toward the fork-based model (see [../05-Collaboration/01-Forks.md](../05-Collaboration/01-Forks.md)), since external contributors don't have write access.

## Why It Matters

A project without clear contribution documentation (`CONTRIBUTING.md`, issue/PR templates, labeled `good first issue`s) creates high friction for potential contributors, who must either guess at expectations or ask — both of which reduce the likelihood of a contribution happening at all. Maintainers, in turn, benefit from structure that filters and organizes incoming contributions, since review time is usually their scarcest resource.

## Core Concepts

- **Contribution documentation** — `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and issue/PR templates set expectations before a contributor writes any code, reducing back-and-forth.
- **Maintainer triage** — new issues and PRs from unfamiliar contributors need to be triaged for validity and scope before deep review, distinct from a team context where trust is already established.
- **Fork-and-PR as the default contribution path** — since external contributors lack write access, this is the primary and often only path for code contributions (see [../05-Collaboration/01-Forks.md](../05-Collaboration/01-Forks.md)).
- **Semantic versioning and changelogs** — external consumers of the project depend on predictable versioning ([../06-Professional-Git-Workflow/05-Semantic-Versioning.md](../06-Professional-Git-Workflow/05-Semantic-Versioning.md)) to know whether upgrading is safe.
- **Governance** — larger open-source projects define who has merge rights, how disputes are resolved, and how new maintainers are added; smaller projects often have this concentrated in a single maintainer by default.

## How It Works

A contributor reads `CONTRIBUTING.md`, finds or opens an issue, forks the repository, implements the change on a branch following the project's conventions, and opens a PR referencing the issue. A maintainer triages the PR, requests changes if needed, and merges once satisfied. Periodically, accumulated merged changes are released following the project's versioning scheme, with a changelog summarizing what changed for consumers.

## Commands / Syntax

```bash
# Maintainer side: labeling and triaging incoming issues
gh issue list --label "needs-triage"
gh issue edit 112 --add-label "bug,good first issue" --remove-label "needs-triage"

# Maintainer side: reviewing and merging an external PR
gh pr checkout 87   # test locally before approving
gh pr review 87 --approve --body "Thanks for the contribution — LGTM."
gh pr merge 87 --squash

# Maintainer side: cutting a release after enough merged PRs accumulate
gh release create v1.6.0 --generate-notes
```

Related topics: [../05-Collaboration/06-Open-Source-Contribution.md](../05-Collaboration/06-Open-Source-Contribution.md), [../CONTRIBUTING.md](../CONTRIBUTING.md)