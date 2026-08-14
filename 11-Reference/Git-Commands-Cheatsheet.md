# Git Commands Cheatsheet

Quick reference for commonly used Git commands, grouped by task. For explanations, see the linked sections.

## Setup — [01-Git-Fundamentals](../01-Git-Fundamentals/)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git --version
```

## Starting a Repository — [02-Basic-Git-Commands](../02-Basic-Git-Commands/)

```bash
git init                          # new repository
git clone <url>                   # copy an existing repository
```

## Everyday Workflow

```bash
git status                        # what changed?
git add <file>                    # stage a file
git add .                         # stage everything in current dir
git add -p                        # stage interactively, hunk by hunk
git commit -m "message"           # commit staged changes
git commit -am "message"          # stage tracked files + commit
git log --oneline --graph --all   # view history
git diff                          # unstaged changes
git diff --staged                 # staged changes
```

## Syncing with a Remote

```bash
git remote add origin <url>
git remote -v
git push -u origin main           # first push, sets tracking
git push                          # subsequent pushes
git pull                          # fetch + merge
git pull --rebase                 # fetch + rebase
git fetch                         # download only, no integration
```

## Branching — [03-Branches-and-Merging](../03-Branches-and-Merging/)

```bash
git branch                        # list branches
git switch -c feature/x           # create + switch
git switch main                   # switch branch
git branch -d feature/x           # delete (merged only)
git branch -D feature/x           # force delete
git merge feature/x               # merge into current branch
git merge --no-ff feature/x       # merge, always create merge commit
git rebase main                   # replay current branch onto main
```

## Undoing Things — [07-Advanced-Git](../07-Advanced-Git/)

```bash
git restore <file>                # discard unstaged changes to a file
git restore --staged <file>       # unstage a file
git commit --amend                # edit the last commit
git reset --soft HEAD~1           # undo last commit, keep staged
git reset --mixed HEAD~1          # undo last commit, keep unstaged
git reset --hard HEAD~1           # undo last commit, discard changes
git revert <commit>               # undo via a new inverse commit
git stash                         # shelve changes temporarily
git stash pop                     # restore shelved changes
git reflog                        # find "lost" commits
```

## Inspecting History

```bash
git log --author="Name"
git log --since="1 week ago"
git log --grep="keyword"
git log -- path/to/file
git blame path/to/file
git show <commit>
```

## Tags & Releases — [04-GitHub](../04-GitHub/)

```bash
git tag -a v1.0.0 -m "Release notes"
git push origin v1.0.0
git push origin --tags
```

## GitHub CLI Essentials

```bash
gh auth login
gh repo create <name> --public --source=. --push
gh pr create --fill
gh pr merge --squash --delete-branch
gh issue create --title "..." --body "..."
gh release create v1.0.0 --generate-notes
```