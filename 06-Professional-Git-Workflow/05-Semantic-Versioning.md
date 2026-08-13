# Semantic Versioning

> Semantic Versioning (SemVer) is a convention for version numbers in the form MAJOR.MINOR.PATCH, where each segment communicates a specific kind of change.

## Overview

A version number under SemVer is not arbitrary — it's a contract. Given a version like `2.4.1`, consumers of that software can infer, without reading any changelog, what kind of changes to expect relative to the previous version, based purely on which segment changed.

## Why It Matters

Before SemVer, version numbers were often marketing decisions with no consistent meaning, leaving consumers unable to tell whether upgrading was safe without manually reading every change. SemVer solves this by attaching a precise meaning to each part of the number, which is what allows dependency managers (npm, pip, cargo) to automatically resolve compatible versions — `^2.4.1` can safely mean "any 2.x.x version at or above 2.4.1," because the convention guarantees minor and patch releases don't break the public API.

## Core Concepts

- **MAJOR** — incremented for incompatible/breaking API changes. Resets MINOR and PATCH to 0.
- **MINOR** — incremented for backward-compatible new functionality. Resets PATCH to 0.
- **PATCH** — incremented for backward-compatible bug fixes only.
- **Pre-release versions** — suffixes like `-alpha.1`, `-beta.2`, `-rc.1`, indicating a version that precedes the associated normal version and may be unstable.
- **Build metadata** — an optional `+build123` suffix, ignored when determining version precedence.

## How It Works

SemVer applies to a public API or public interface, not to internal implementation details — an internal refactor that doesn't change how the software is used is a PATCH (or not version-bumped at all in some conventions) even if it touches a large amount of code, while removing a single public function is a MAJOR change even if it's a one-line diff. When using [Conventional Commits](02-Conventional-Commits.md), this mapping can be automated directly from commit types: `fix` → PATCH, `feat` → MINOR, any breaking-change marker → MAJOR.

## Commands / Syntax

```bash
# Tag a release following SemVer
git tag -a v1.4.2 -m "Patch release: fix session timeout bug"
git push origin v1.4.2

# package.json version bump commands (Node.js example)
npm version patch   # 1.4.2 -> 1.4.3
npm version minor   # 1.4.2 -> 1.5.0
npm version major   # 1.4.2 -> 2.0.0

# Automated version determination from Conventional Commits
# (via a tool such as semantic-release, not a raw git command)
npx semantic-release
```

Related topics: [02-Conventional-Commits.md](02-Conventional-Commits.md), [06-Release-Workflow.md](06-Release-Workflow.md)