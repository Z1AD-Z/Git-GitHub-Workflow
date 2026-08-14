# Production Workflow

> A workflow for projects deployed to live users, where the branching and release process must account for stability, rollback, and incident response, not just feature development.

## Overview

Once a project has real users depending on it in production, the Git workflow must support more than shipping new features — it needs a defined path for urgent fixes, a reliable way to roll back a bad deployment, and enough discipline in tagging and branching to know exactly what code is running in production at any given time.

## Why It Matters

Without this discipline, incidents become harder to resolve under pressure: if it's unclear exactly which commit is deployed, diagnosing a production bug is slower; if there's no defined hotfix path, an urgent fix has to fight through the same process as routine feature work, delaying resolution; if releases aren't tagged, rolling back to "the last known good version" requires guesswork instead of a direct `git checkout` to a known tag.

## Core Concepts

- **Deployment traceability** — every production deployment should correspond to a specific, tagged commit ([../04-GitHub/08-Tags.md](../04-GitHub/08-Tags.md)), so "what's live right now" is always answerable precisely.
- **Hotfix path** — a defined, expedited process for urgent production fixes, typically branching directly from the production tag/branch rather than from in-progress development work (see [../06-Professional-Git-Workflow/03-Branch-Naming.md](../06-Professional-Git-Workflow/03-Branch-Naming.md) for the `hotfix/` convention).
- **Rollback** — reverting production to a previous known-good state, achieved either by redeploying a previous tag or by using `git revert` on the offending commit(s) (see [../07-Advanced-Git/03-git-revert.md](../07-Advanced-Git/03-git-revert.md)) — never by force-pushing history changes to a production branch.
- **Required CI/CD gates** — deployment pipelines for production typically require passing tests, and often manual approval, before a change reaches live users (see [../08-GitHub-Actions/06-CI-CD-Basics.md](../08-GitHub-Actions/06-CI-CD-Basics.md)).
- **Environments** — separate deployment targets (staging, production) that a change passes through sequentially, each with its own verification before promotion to the next.

## How It Works

Routine work follows the team workflow ([03-Team-Project.md](03-Team-Project.md)): feature branches, PR review, CI, merge to `main`. Deployment to production happens from tagged releases, cut following the release workflow ([../06-Professional-Git-Workflow/06-Release-Workflow.md](../06-Professional-Git-Workflow/06-Release-Workflow.md)). If a critical bug reaches production, a `hotfix/` branch is created directly from the current production tag, fixed and tested in isolation, merged back into both the production branch and `main` (so the fix isn't lost on the next regular release), and deployed immediately as a new patch version.

## Commands / Syntax

```bash
# Cutting a production release
git switch main
git pull
npm version patch -m "chore(release): %s"
git push --follow-tags
gh release create --generate-notes

# Urgent hotfix, branched from the current production tag
git switch -c hotfix/critical-payment-bug v2.4.1
# ... fix, test, commit ...
git switch main
git merge hotfix/critical-payment-bug   # ensure main also gets the fix
npm version patch -m "chore(release): %s"
git push --follow-tags

# Rollback via revert (preferred over force-push on shared branches)
git revert <bad-commit-hash>
git push
```

Related topics: [03-Team-Project.md](03-Team-Project.md), [../06-Professional-Git-Workflow/06-Release-Workflow.md](../06-Professional-Git-Workflow/06-Release-Workflow.md), [../07-Advanced-Git/03-git-revert.md](../07-Advanced-Git/03-git-revert.md)