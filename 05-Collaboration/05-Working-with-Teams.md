# Working with Teams

> Team-based collaboration on GitHub relies on organizational structures — Organizations, Teams, and permission levels — layered on top of the same underlying Git operations.

## Overview

Individual repositories work well for solo projects, but coordinated team development requires additional structure: shared ownership of repositories, defined permission levels for different roles, and rules enforced consistently across everyone's contributions rather than relying on individual discipline alone.

## Why It Matters

As a team grows, informal coordination (verbally agreeing "don't push directly to main") breaks down — someone eventually will, by accident or under deadline pressure. GitHub Organizations and branch protection convert these informal agreements into enforced rules: permissions restrict who can do what, and branch protection rules block actions (like direct pushes to a protected branch) regardless of individual intent.

## Core Concepts

- **Organization** — a shared account that owns repositories collectively, distinct from any individual member's personal account.
- **Teams** — named groups within an organization, used to grant the same permissions to multiple people at once rather than individually.
- **Permission levels** — Read (view and clone), Triage (manage issues/PRs without write access to code), Write (push branches, merge PRs), Maintain (additional repo management), Admin (full control including settings and access).
- **Branch protection rules** — repository settings that can require PR review, passing status checks, up-to-date branches, or signed commits before allowing a merge to a specific branch (typically `main`).
- **CODEOWNERS** — a file (`.github/CODEOWNERS`) that automatically requests review from specific people or teams based on which files a PR touches.

## How It Works

Repository access in a team context is typically granted through Team membership rather than per-individual, so that adding someone to a Team automatically grants them the Team's configured permissions across every repository it has access to. Branch protection rules are configured per-branch and apply uniformly regardless of a contributor's permission level (short of Admin, which can bypass them if explicitly allowed) — this is what makes rules like "PRs require one approval" actually enforced rather than merely a stated convention.

## Commands / Syntax

Team and permission configuration is done through the GitHub web UI or API; day-to-day Git usage is unaffected by team structure:

```bash
# Example CODEOWNERS file content (not a git command, a repo file)
# */api/           @backend-team
# */frontend/       @frontend-team
# *.md              @docs-team

# GitHub CLI: check current authenticated user's role context
gh api /repos/org-name/repo-name/collaborators/username/permission
```

Related topics: [../06-Professional-Git-Workflow/07-Git-Workflow.md](../06-Professional-Git-Workflow/07-Git-Workflow.md), [../10-Real-World-Workflows/03-Team-Project.md](../10-Real-World-Workflows/03-Team-Project.md)