# Introduction to GitHub Actions

> GitHub Actions is GitHub's built-in automation and CI/CD system, running scripted workflows in response to repository events.

## Overview

GitHub Actions allows a repository to define automated processes — running tests, building artifacts, deploying code, labeling issues — triggered by events like a push, a pull request, or a schedule. Workflows are defined as YAML files stored in the repository itself, under `.github/workflows/`.

## Why It Matters

Manually running tests and builds before every merge is error-prone and easy to skip under time pressure. Automating this through CI (Continuous Integration) ensures every change is checked consistently, regardless of who made it or how much time pressure they were under, and surfaces failures immediately in the pull request itself — directly connecting the safeguard to the review process described in [../05-Collaboration/02-Pull-Request-Workflow.md](../05-Collaboration/02-Pull-Request-Workflow.md).

## Core Concepts

- **Workflow** — a YAML file defining one automated process, including what triggers it and what it does.
- **Event** — the trigger that starts a workflow run (a push, a pull request, a schedule, a manual dispatch) — covered in detail in [03-Events.md](03-Events.md).
- **Job** — a set of steps that run on the same runner (virtual machine); a workflow can have multiple jobs, run in parallel or sequenced with dependencies.
- **Step** — an individual command or reusable action within a job.
- **Runner** — the virtual machine (or self-hosted machine) that executes a job; GitHub provides hosted runners for Linux, macOS, and Windows.
- **Action** — a reusable, packaged unit of automation (e.g., `actions/checkout`) that can be referenced as a step, avoiding the need to write common logic from scratch.

## How It Works

When a defined event occurs (e.g., a push to `main`), GitHub reads the corresponding workflow file, provisions a runner, and executes the defined jobs and steps in that isolated environment, reporting status (success, failure, in-progress) back to the triggering commit or pull request. Results are visible directly on the PR as status checks, and can be configured as required before merging is allowed.

## Commands / Syntax

```yaml
# .github/workflows/example.yml
name: Example Workflow
on: [push]

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Hello from GitHub Actions"
```

```bash
# View workflow runs via GitHub CLI
gh run list

# View the log of a specific run
gh run view <run-id> --log
```

Related topics: [02-Workflow-Structure.md](02-Workflow-Structure.md), [06-CI-CD-Basics.md](06-CI-CD-Basics.md)