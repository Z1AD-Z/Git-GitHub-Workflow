# Lab 04 — Pull Request

> Goal: practice the full GitHub pull request workflow, from branch to merged PR.

## Prerequisites

- A GitHub repository pushed from [Lab 01](../01-First-Repository/README.md) (or any repository you have write access to).
- GitHub CLI installed and authenticated (`gh auth login`) — optional but recommended for the CLI steps.

## Steps

1. **Create a feature branch and push it**

   ```bash
   git switch main
   git pull
   git switch -c feature/add-contributing-note
   echo -e "\n## Contributing\n\nSee CONTRIBUTING.md for guidelines." >> README.md
   git add README.md
   git commit -m "docs: add contributing note to README"
   git push -u origin feature/add-contributing-note
   ```

2. **Open a pull request**

   Via GitHub CLI:
   ```bash
   gh pr create --base main --title "docs: add contributing note" \
     --body "Adds a short pointer to CONTRIBUTING.md in the README."
   ```

   Or via the GitHub web UI: navigate to the repository, click "Compare & pull request" on the pushed branch.

3. **Review the PR**

   Open the PR in the browser. Confirm the diff shows exactly the intended change, nothing more.

4. **(Optional) Add a review comment**

   If you have a collaborator, ask them to review; otherwise, self-review by reading through the diff as if you were seeing it for the first time.

5. **Merge the PR**

   ```bash
   gh pr merge --squash --delete-branch
   ```

   Or click "Squash and merge" in the GitHub UI.

6. **Sync your local `main`**

   ```bash
   git switch main
   git pull
   git log --oneline
   ```

## Verify

- The PR shows as "Merged" on GitHub.
- `README.md` on `main` (locally, after pulling) contains the Contributing section.
- The feature branch no longer exists (locally, run `git branch -a` to confirm it was deleted remotely and prune with `git fetch --prune` if needed).

## What This Demonstrates

The complete pull request lifecycle from [../../05-Collaboration/02-Pull-Request-Workflow.md](../../05-Collaboration/02-Pull-Request-Workflow.md): branch → push → PR → review → merge → sync.