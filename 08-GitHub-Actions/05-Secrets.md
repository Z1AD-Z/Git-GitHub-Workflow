# Secrets

> Secrets are encrypted repository- or organization-level variables used to pass sensitive values (API keys, deployment credentials) into workflows without exposing them in the workflow file itself.

## Overview

Workflow files are plain text, committed to the repository and often public. Storing credentials directly in them would expose those credentials to anyone with read access. GitHub Secrets solve this by storing sensitive values encrypted, separately from the repository content, and injecting them into a workflow run only at execution time as environment variables.

## Why It Matters

Committing a credential into a workflow file (or anywhere in a repository) has the same consequence described in [../06-Professional-Git-Workflow/04-Gitignore.md](../06-Professional-Git-Workflow/04-Gitignore.md): because Git history is effectively permanent, a leaked secret must be treated as compromised and rotated, even after being removed. Secrets exist specifically to avoid this category of mistake for CI/CD credentials.

## Core Concepts

- **Repository secrets** — configured per-repository, accessible only to workflows running in that repository.
- **Environment secrets** — scoped to a specific deployment environment (e.g., `production`), optionally requiring manual approval before a job that uses them can run.
- **Organization secrets** — shared across multiple repositories within an organization, with configurable access restrictions per repository.
- **Masking** — GitHub automatically redacts secret values from workflow logs if they appear in output, reducing (but not eliminating — see below) the risk of accidental exposure.

## How It Works

Secrets are stored encrypted at rest and are decrypted only within the runner environment when referenced via the `secrets` context, injected as environment variables for that job/step. They are never exposed in the workflow file itself, in the GitHub UI after creation, or via the API — only referenced by name. Secrets used in pull requests from forks are restricted by default, since a malicious fork could otherwise attempt to exfiltrate secrets via a crafted workflow.

## Commands / Syntax

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to production
        env:
          API_KEY: ${{ secrets.PRODUCTION_API_KEY }}
        run: ./deploy.sh
```

```bash
# Setting a secret via the GitHub CLI
gh secret set PRODUCTION_API_KEY --body "the-actual-key-value"

# Listing configured secrets (values are never shown)
gh secret list
```

**Common mistake:** echoing a secret directly to logs for debugging (`run: echo $API_KEY`) — while GitHub masks known secret values in output, deliberately manipulating or partially transforming a secret before printing it can bypass masking; secrets should never be printed even for debugging.

Related topics: [../06-Professional-Git-Workflow/04-Gitignore.md](../06-Professional-Git-Workflow/04-Gitignore.md), [04-Jobs-and-Steps.md](04-Jobs-and-Steps.md)