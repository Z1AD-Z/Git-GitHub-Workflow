# CI/CD Basics

> Continuous Integration (CI) and Continuous Deployment/Delivery (CD) are practices for automatically validating and shipping code changes, implemented in this repository's context via GitHub Actions.

## Overview

CI refers to automatically building and testing every change, typically on every push or pull request, so integration problems are caught immediately rather than discovered later when multiple changes have accumulated. CD extends this by automating the release process itself — either automatically deploying every change that passes CI (Continuous Deployment) or automating the release process up to a manual approval gate (Continuous Delivery).

## Why It Matters

Before CI became standard practice, integration problems (code from different contributors that worked individually but broke when combined) were often discovered only at release time, when they were expensive and stressful to diagnose. Running the same checks automatically and immediately on every change surfaces these problems while the context is still fresh, directly in the pull request — connecting back to the review process in [../05-Collaboration/03-Code-Review.md](../05-Collaboration/03-Code-Review.md).

## Core Concepts

- **Continuous Integration** — automatically building and testing every change; the baseline practice this repository's Actions examples implement.
- **Continuous Delivery** — CI plus automated preparation of a release-ready build, with deployment gated behind manual approval.
- **Continuous Deployment** — CI plus fully automatic deployment of every change that passes checks, with no manual gate.
- **Pipeline** — the full sequence of automated stages a change passes through: typically lint → test → build → (deploy).
- **Required status checks** — branch protection configuration that blocks merging until specified CI jobs pass, making CI results enforced rather than advisory (see [../05-Collaboration/05-Working-with-Teams.md](../05-Collaboration/05-Working-with-Teams.md)).

## How It Works

A typical pipeline, implemented as a GitHub Actions workflow, runs on every pull request: install dependencies, run linters, run the test suite, and build the project to confirm it compiles/bundles successfully. If all stages pass, the PR shows green status checks; if configured as required, the merge button remains disabled until they do. A separate, more restrictive workflow — triggered only on pushes to `main` or on tagged releases — handles the deployment stage, since deployment typically shouldn't run for every experimental branch.

## Commands / Syntax

```yaml
name: CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build

  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: ci
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Related topics: [01-Introduction.md](01-Introduction.md), [../06-Professional-Git-Workflow/06-Release-Workflow.md](../06-Professional-Git-Workflow/06-Release-Workflow.md)