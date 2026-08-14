# Lab 06 — GitHub Actions

> Goal: create a minimal CI workflow that runs automatically on every push and pull request.

## Prerequisites

- A GitHub repository with at least one commit, pushed to GitHub (e.g., from [Lab 01](../01-First-Repository/README.md)).

## Steps

1. **Create the workflows directory**

   ```bash
   mkdir -p .github/workflows
   ```

2. **Create a minimal workflow file**

   `.github/workflows/ci.yml`:
   ```yaml
   name: CI

   on:
     push:
       branches: [main]
     pull_request:
       branches: [main]

   jobs:
     check:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: Confirm README exists
           run: test -f README.md && echo "README.md found"
         - name: List repository files
           run: ls -la
   ```

3. **Commit and push the workflow**

   ```bash
   git add .github/workflows/ci.yml
   git commit -m "ci: add minimal workflow to verify repository structure"
   git push
   ```

4. **Observe the run**

   On GitHub, open the "Actions" tab. A run should appear automatically, triggered by the push.

   ```bash
   gh run list
   gh run view --log
   ```

5. **Trigger it via a pull request**

   ```bash
   git switch -c test/trigger-ci
   echo "test" >> README.md
   git add README.md
   git commit -m "test: trigger CI via PR"
   git push -u origin test/trigger-ci
   gh pr create --fill
   ```

   Confirm the CI check appears directly on the PR.

6. **(Optional) Make the check required** — in the repository's Settings → Branches → Branch protection rules, require the `check` status check to pass before merging into `main`.

## Verify

- The Actions tab shows a successful run for both the direct push and the pull request.
- The PR page shows a green check mark corresponding to the workflow.

## What This Demonstrates

A minimal but complete CI pipeline as described in [../../08-GitHub-Actions/06-CI-CD-Basics.md](../../08-GitHub-Actions/06-CI-CD-Basics.md), including how workflow results surface directly in the pull request review process.