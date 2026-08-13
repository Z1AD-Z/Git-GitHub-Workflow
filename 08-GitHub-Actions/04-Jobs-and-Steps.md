# Jobs and Steps

> Jobs are independent units of execution within a workflow; steps are the ordered commands and actions that make up a job.

## Overview

A workflow can contain multiple jobs, each running on its own isolated runner, potentially in parallel. Within each job, steps execute sequentially in the same runner environment, sharing filesystem state with each other but not with steps in other jobs.

## Why It Matters

Structuring work correctly into jobs versus steps affects both speed and reliability. Independent checks (linting, unit tests, a separate integration test suite) placed in separate jobs run in parallel, reducing total CI time; but they run on separate runners, so state (like an installed dependency) must be re-established in each job unless explicitly shared via caching or artifacts. Steps within a single job, by contrast, share the same filesystem automatically.

## Core Concepts

- **Job isolation** — each job gets a fresh runner instance; nothing persists between jobs except what's explicitly passed via `needs` outputs, artifacts, or caching.
- **Step types** — a step either runs a shell command directly (`run:`) or invokes a reusable action (`uses:`), which can itself be a multi-step packaged process.
- **`needs`** — declares a dependency between jobs, making one wait for another's success (and optionally reference its outputs) rather than running in parallel by default.
- **Matrix strategy** — runs the same job multiple times with different variable combinations (e.g., testing across multiple Node.js versions or operating systems) in parallel.
- **Artifacts** — files produced by one job that can be uploaded and then downloaded by a later job in the same workflow run.

## How It Works

Within a job, each step executes in order on the shared runner filesystem; if any step fails, subsequent steps in that job are skipped by default (unless configured with `continue-on-error` or conditional `if` logic), and the job is marked failed. Jobs without a `needs` dependency on each other are scheduled to run concurrently, up to the account's concurrency limits.

## Commands / Syntax

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm test

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - run: echo "Deploying built artifact..."
```

Related topics: [02-Workflow-Structure.md](02-Workflow-Structure.md), [05-Secrets.md](05-Secrets.md)