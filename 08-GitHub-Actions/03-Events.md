# Events

> Events are the triggers that determine when a workflow runs, ranging from repository activity to schedules to manual invocation.

## Overview

The `on` key in a workflow file specifies which event(s) cause it to run. GitHub supports a wide range of event types, corresponding to nearly every kind of repository activity, plus time-based and manually triggered runs.

## Why It Matters

Choosing the right trigger — and scoping it correctly with filters — determines whether a workflow runs when it should, and, just as importantly, doesn't run wastefully when it shouldn't. A test suite triggered on every push to every branch, including branches with no open PR, burns CI minutes without providing proportional value; scoping triggers to `pull_request` and pushes to `main` is usually more appropriate.

## Core Concepts

- **`push`** — runs when commits are pushed to the repository, optionally filtered by branch or tag pattern.
- **`pull_request`** — runs when a PR is opened, updated, or otherwise changes state; the most common trigger for CI checks, since it runs against the exact merge result.
- **`schedule`** — runs on a cron-based schedule, useful for periodic tasks (nightly builds, dependency checks) independent of any code change.
- **`workflow_dispatch`** — allows manually triggering a workflow from the GitHub UI or API, useful for on-demand deployments or maintenance tasks.
- **`release`** — runs when a release is published, commonly used to trigger publishing steps.
- **Path and branch filters** — restrict a trigger to only fire when specific files or branches are involved, avoiding unnecessary runs (e.g., only running docs-related checks when `.md` files change).

## How It Works

When an event matching a workflow's `on` configuration occurs on the repository, GitHub queues a run of that workflow, passing event-specific context (e.g., which branch, which PR number, which commit) into the workflow via the `github` context object, accessible within steps.

## Commands / Syntax

```yaml
# Multiple event types, with filters
on:
  push:
    branches: [main]
    paths-ignore:
      - '**.md'
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 3 * * *'   # daily at 03:00 UTC
  workflow_dispatch:        # allows manual "Run workflow" button

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Triggered by ${{ github.event_name }}"
```

Related topics: [02-Workflow-Structure.md](02-Workflow-Structure.md), [06-CI-CD-Basics.md](06-CI-CD-Basics.md)