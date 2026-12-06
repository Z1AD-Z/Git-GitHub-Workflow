# Contributing to Git-GitHub-Workflow

This repository is a documentation project. Contributions are evaluated on technical accuracy, clarity, and consistency with the existing structure and tone.

## Ways to Contribute

- **Corrections** — fix inaccurate explanations, outdated commands, or broken links.
- **Clarifications** — improve explanations that are technically correct but hard to follow.
- **New content** — add examples, edge cases, or entire topics not yet covered, provided they fit the existing structure.
- **Lab exercises** — extend `09-Practical-Labs` with new hands-on scenarios.

## Before You Start

1. Check open [Issues](https://github.com/Z1AD-Z/Git-GitHub-Workflow/issues) to see if the change is already being tracked.
2. For substantial additions (a new section or lab), open an issue first to discuss scope before writing content.
3. For small fixes (typos, broken links, minor clarifications), a pull request without a prior issue is fine.

## Document Standards

Every document in this repository (outside `assets/` and reference files) follows this structure:

```markdown
# Title

> Short technical definition or purpose.

## Overview
## Why It Matters
## Core Concepts
## How It Works
## Commands / Syntax
```

When contributing content:

- Explain *why* a concept or command exists, not just what it does.
- Include at least one practical example (a command, a snippet, or a short scenario).
- Avoid filler sentences and generic AI-style openers (e.g., "Git is a powerful tool...").
- Use accurate, current command syntax. Verify against `git help <command>` or the official Git documentation before submitting.
- Keep terminology consistent with [11-Reference/Glossary.md](11-Reference/Glossary.md).

## Commit and Branch Conventions

This repository follows the conventions documented in [06-Professional-Git-Workflow](06-Professional-Git-Workflow/):

- Branch names: `docs/<topic>`, `fix/<topic>`, or `feature/<topic>`
- Commit messages: [Conventional Commits](06-Professional-Git-Workflow/02-Conventional-Commits.md) format, e.g. `docs(branching): clarify fast-forward merge example`

## Submitting a Pull Request

1. Fork the repository and create a branch from `main`.
2. Make your changes, following the document standards above.
3. Verify all internal links resolve correctly.
4. Open a pull request with a clear description of what changed and why.
5. Respond to review feedback; PRs are merged once accuracy and consistency are confirmed.

## Code of Conduct

Participation in this project is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Author

**Z1AD-Z**

Computer Science Student | Systems & Networks | Cybersecurity

- GitHub: [@Z1AD-Z](https://github.com/Z1AD-Z)