# Workflow Structure

> A GitHub Actions workflow file is structured YAML defining a name, triggers, and one or more jobs composed of steps.

## Overview

Every workflow file lives at `.github/workflows/<name>.yml` and follows a consistent top-level structure: `name` (display name), `on` (triggers), and `jobs` (the actual work). Understanding this structure is a prerequisite to reading or writing any workflow, regardless of what it automates.

## Why It Matters

Because workflows are just YAML committed to the repository, they are version-controlled, reviewable in pull requests like any other code, and auditable through normal Git history — a meaningful advantage over CI configuration managed outside the codebase, where changes to the pipeline itself aren't tracked alongside the code they build and test.

## Core Concepts

- **`name`** — the workflow's display name in the GitHub Actions UI (optional; defaults to the file path if omitted).
- **`on`** — the trigger(s) that start the workflow; can be a single event, a list, or a detailed configuration with filters (branches, paths, tags) — see [03-Events.md](03-Events.md).
- **`jobs`** — a map of job IDs to job definitions; each job runs on its own runner instance and, by default, in parallel with other jobs unless dependencies are declared.
- **`runs-on`** — specifies the runner environment for a job (e.g., `ubuntu-latest`, `windows-latest`, `macos-latest`).
- **`steps`** — an ordered list within a job; each step either runs a shell command (`run`) or invokes a reusable action (`uses`).
- **`env`** — environment variables, settable at the workflow, job, or step level.

## How It Works

GitHub parses the workflow YAML when a matching event fires, resolves the specified jobs and their dependencies (via `needs`), provisions a fresh runner for each job, and executes its steps sequentially, stopping the job (by default) on the first failing step. Multiple jobs without a `needs` relationship run concurrently, which is used to parallelize independent checks (e.g., running lint and tests simultaneously).

## Commands / Syntax

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint          # waits for lint to succeed before running
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test

  build:
    runs-on: ubuntu-latest
    needs: [lint, test]  # waits for both to succeed
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
```

Related topics: [01-Introduction.md](01-Introduction.md), [04-Jobs-and-Steps.md](04-Jobs-and-Steps.md)