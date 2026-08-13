# Open Source Contribution

> Contributing to an open-source project follows the fork-and-pull-request model, guided by the project's own contribution documentation and community norms.

## Overview

Open-source contribution combines several concepts already covered — forking, branching, pull requests, code review — applied to a project maintained by people you don't work with directly, under norms that are typically documented rather than assumed. Successful contribution depends as much on following those norms as on the technical correctness of the change itself.

## Why It Matters

Open-source maintainers, often volunteers, review contributions against limited time. A contribution that ignores the project's stated process (skipping the issue discussion for a large change, ignoring the PR template, not running the test suite) creates avoidable friction and is far more likely to be rejected or ignored than one that follows the project's documented expectations closely.

## Core Concepts

- **CONTRIBUTING.md** — a project's own contribution guide (see this repository's [CONTRIBUTING.md](../CONTRIBUTING.md) for an example), typically specifying coding standards, commit conventions, and the review process.
- **Good first issue** — a label many projects use to flag issues suitable for newcomers unfamiliar with the codebase.
- **Discuss before large changes** — most projects expect significant changes to be discussed in an issue before a PR is opened, to avoid wasted effort on an approach the maintainers wouldn't accept.
- **CLA (Contributor License Agreement)** — some projects require contributors to sign an agreement clarifying the licensing of their contribution before it can be merged.

## How It Works

A typical open-source contribution: read `CONTRIBUTING.md` and the Code of Conduct; find or open an issue describing the change; fork the repository ([01-Forks.md](01-Forks.md)); branch, implement, and test the change locally, following the project's style and commit conventions; open a PR referencing the issue, following any PR template provided; respond to maintainer feedback, which may include multiple rounds of review; and, once merged, the contribution becomes part of the project's permanent history, attributed to the contributor.

## Commands / Syntax

```bash
# Fork via GitHub CLI, then clone
gh repo fork owner/project --clone

cd project
git remote -v   # confirm origin = your fork, upstream = original (if configured by gh)

# Create a focused branch for the contribution
git switch -c fix/broken-link-in-docs

# ... make the change, following CONTRIBUTING.md guidelines ...
git add .
git commit -m "docs: fix broken link in installation guide"
git push -u origin fix/broken-link-in-docs

# Open the PR against the original repository
gh pr create --repo owner/project --title "docs: fix broken link in installation guide"
```

Related topics: [01-Forks.md](01-Forks.md), [../CONTRIBUTING.md](../CONTRIBUTING.md), [../CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md)