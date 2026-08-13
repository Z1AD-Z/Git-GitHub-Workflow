# Release Workflow

> A release workflow defines the repeatable sequence of steps a project follows to go from "code on a branch" to "a published, versioned release."

## Overview

Releasing software is more than tagging a commit — it typically involves freezing scope, verifying stability, generating a changelog, bumping the version number consistently across the project, and publishing artifacts. A defined release workflow makes this sequence repeatable and low-risk, rather than an improvised process that varies release to release.

## Why It Matters

Ad hoc releases are a common source of production incidents: a version number forgotten in one file but not another, a changelog that omits a breaking change, a release tagged from the wrong commit. A documented, ideally automated, release workflow removes these failure points by making every release follow the same verified steps.

## Core Concepts

- **Release branch** — for projects using Git Flow-style strategies, a dedicated branch used to stabilize a release (only bug fixes allowed, no new features) while `main`/`develop` continues forward (see [../03-Branches-and-Merging/07-Branch-Strategies.md](../03-Branches-and-Merging/07-Branch-Strategies.md)).
- **Version bump** — updating the version number in the project's manifest file(s) (`package.json`, `pyproject.toml`, `Cargo.toml`) to match the new release, following [Semantic Versioning](05-Semantic-Versioning.md).
- **Changelog generation** — compiling a human-readable summary of changes since the last release, ideally derived automatically from [Conventional Commits](02-Conventional-Commits.md).
- **Release automation** — tools (`semantic-release`, `release-please`, custom CI workflows) that perform version bumping, changelog generation, tagging, and publishing automatically based on commit history.

## How It Works

A typical manual workflow: confirm the target branch is stable and all required PRs are merged → bump the version number and update the changelog → commit that change → tag the commit → push both the commit and the tag → create a GitHub Release from the tag ([../04-GitHub/07-Releases.md](../04-GitHub/07-Releases.md)) → publish any build artifacts (npm package, Docker image, compiled binary) to their respective registries. Automated workflows perform the same sequence triggered by a merge to the release branch, using [GitHub Actions](../08-GitHub-Actions/) or a similar CI system.

## Commands / Syntax

```bash
# Manual release sequence
git switch main
git pull
npm version minor -m "chore(release): %s"   # bumps version, commits, tags
git push --follow-tags

gh release create v1.5.0 --generate-notes

# Automated release (conceptual — runs in CI, not locally)
# .github/workflows/release.yml triggers on push to main:
#   - runs tests
#   - runs `semantic-release`, which determines version bump from
#     commit history, updates CHANGELOG.md, tags, and publishes
```

Related topics: [05-Semantic-Versioning.md](05-Semantic-Versioning.md), [../04-GitHub/07-Releases.md](../04-GitHub/07-Releases.md), [../08-GitHub-Actions/06-CI-CD-Basics.md](../08-GitHub-Actions/06-CI-CD-Basics.md)