# GitHub Cheatsheet

Quick reference for GitHub-specific concepts and CLI usage. For explanations, see [04-GitHub](../04-GitHub/) and [05-Collaboration](../05-Collaboration/).

## Repository Basics

| Action | Command / Location |
|---|---|
| Create a repo | `gh repo create <name> --public\|--private --source=. --push` |
| Clone a repo | `git clone https://github.com/<owner>/<repo>.git` |
| Fork a repo | `gh repo fork <owner>/<repo> --clone` |
| View repo details | `gh repo view --web` |
| Change remote URL (HTTPS→SSH) | `git remote set-url origin git@github.com:<owner>/<repo>.git` |

## Issues

```bash
gh issue list
gh issue create --title "Title" --body "Description"
gh issue view 42
gh issue close 42
gh issue reopen 42
gh issue edit 42 --add-label "bug,priority:high"
```

## Pull Requests

```bash
gh pr create --base main --head feature/x --title "..." --body "..."
gh pr create --fill                # auto-fill from commit(s)
gh pr create --draft               # open as draft
gh pr list
gh pr view 17 --web
gh pr checkout 17                  # check out a PR locally
gh pr review 17 --approve
gh pr review 17 --request-changes --body "..."
gh pr merge 17 --squash --delete-branch
```

## Releases & Tags

```bash
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0
gh release create v1.2.0 --generate-notes
gh release list
```

## Secrets & Actions

```bash
gh secret set MY_SECRET --body "value"
gh secret list
gh run list
gh run view <run-id> --log
gh workflow run <workflow-name>
```

## PR Linking Keywords (used in PR description, not CLI)

| Keyword | Effect |
|---|---|
| `Closes #42` | Closes issue 42 on merge |
| `Fixes #42` | Same as Closes |
| `Resolves #42` | Same as Closes |

## Common Web UI Paths

| Feature | URL pattern |
|---|---|
| Issues | `github.com/<owner>/<repo>/issues` |
| Pull Requests | `github.com/<owner>/<repo>/pulls` |
| Actions | `github.com/<owner>/<repo>/actions` |
| Settings → Branches | `github.com/<owner>/<repo>/settings/branches` |
| Settings → Secrets | `github.com/<owner>/<repo>/settings/secrets/actions` |