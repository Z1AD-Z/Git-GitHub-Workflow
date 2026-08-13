# Conventional Commits

> Conventional Commits is a formal specification for structuring commit messages with a type prefix, enabling automated tooling to parse and act on commit history.

## Overview

Conventional Commits standardizes the free-form discipline described in [01-Commit-Conventions.md](01-Commit-Conventions.md) into a machine-parsable format: `<type>(<optional scope>): <description>`. Because the format is consistent, tools can automatically generate changelogs, determine the next semantic version number, and categorize what changed — without any manual bookkeeping.

## Why It Matters

Manually maintaining a changelog and manually deciding whether a release is a major, minor, or patch version are both error-prone, easily-forgotten tasks. Conventional Commits shifts that information into the commit message itself, at the moment the change is made, allowing tools like `semantic-release` or `standard-version` to derive changelogs and version bumps automatically and consistently.

## Core Concepts

- **Type** — the required prefix classifying the commit: `feat` (new feature), `fix` (bug fix), `docs` (documentation only), `style` (formatting, no logic change), `refactor` (neither a fix nor a feature), `test` (adding/correcting tests), `chore` (tooling, dependencies, maintenance).
- **Scope** (optional) — the area of the codebase affected, in parentheses after the type: `feat(auth):`, `fix(api):`.
- **Breaking change** — indicated either with a `!` after the type/scope (`feat(api)!:`) or a `BREAKING CHANGE:` footer, both of which map to a major version bump under Semantic Versioning.
- **Description** — a short, imperative summary following the type/scope, e.g., `feat(auth): add password reset flow`.

## How It Works

Each commit's type maps directly to a category of change relevant to versioning: `fix` commits trigger a patch version bump, `feat` commits trigger a minor bump, and any commit marked as a breaking change triggers a major bump (see [05-Semantic-Versioning.md](05-Semantic-Versioning.md)). Changelog generators scan commit history since the last release, group commits by type, and produce a formatted changelog automatically — which only works reliably if every commit consistently follows the format.

## Commands / Syntax

```bash
# Feature
git commit -m "feat(cart): add support for promo codes"

# Bug fix with scope
git commit -m "fix(auth): correct expired-token redirect loop"

# Breaking change (note the !)
git commit -m "feat(api)!: remove deprecated v1 endpoints"

# Documentation-only change
git commit -m "docs(readme): clarify installation prerequisites"

# Commit with a breaking-change footer instead of !
git commit -m "feat(config): change default timeout unit to milliseconds

BREAKING CHANGE: timeout values previously in seconds must be
multiplied by 1000 in existing configuration files."
```

Related topics: [01-Commit-Conventions.md](01-Commit-Conventions.md), [05-Semantic-Versioning.md](05-Semantic-Versioning.md)