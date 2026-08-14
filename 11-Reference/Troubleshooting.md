# Troubleshooting

Common Git/GitHub problems, their causes, and their fixes.

## "fatal: not a git repository"

**Cause:** the current directory (or none of its parents) contains a `.git` folder.
**Fix:** confirm you're in the right directory (`pwd`), or run `git init` / `git clone` if the repository hasn't been set up yet.

## "Your branch is ahead of 'origin/main' by N commits"

**Cause:** local commits exist that haven't been pushed yet.
**Fix:** `git push`. This is informational, not an error.

## Push rejected: "Updates were rejected because the remote contains work that you do not have locally"

**Cause:** the remote branch has commits your local branch doesn't (someone else pushed first, or history diverged).
**Fix:** `git pull` (merge or rebase) to integrate the remote changes, resolve any conflicts, then push again. See [../02-Basic-Git-Commands/08-git-push.md](../02-Basic-Git-Commands/08-git-push.md).

## Merge conflict markers left in a file after a "successful" commit

**Cause:** conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) weren't fully removed before staging and committing.
**Fix:** edit the file to remove all markers and resolve to the correct final content, then `git add` and amend or commit again. See [../03-Branches-and-Merging/05-Merge-Conflicts.md](../03-Branches-and-Merging/05-Merge-Conflicts.md).

## Accidentally committed to the wrong branch

**Cause:** forgot to create/switch to a feature branch before committing.
**Fix (if not yet pushed):**
```bash
git branch feature/correct-branch   # create a branch at the current commit
git reset --hard HEAD~1             # remove the commit from the current branch
git switch feature/correct-branch   # continue work on the correct branch
```

## "I lost commits after a reset/rebase"

**Cause:** history was rewritten and the previous state is no longer reachable via `git log`.
**Fix:** commits are very often still recoverable via `git reflog`. See [../07-Advanced-Git/07-Recovering-Lost-Changes.md](../07-Advanced-Git/07-Recovering-Lost-Changes.md).

## "Permission denied (publickey)" when pushing/pulling via SSH

**Cause:** no SSH key configured, or the configured key isn't added to your GitHub account.
**Fix:**
```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub   # add this to GitHub: Settings → SSH and GPG keys
ssh -T git@github.com       # test the connection
```

## Repeated password prompts when using HTTPS

**Cause:** no credential manager configured, or a Personal Access Token (PAT) is required (GitHub no longer accepts account passwords for Git operations).
**Fix:** configure a credential manager (`git config --global credential.helper manager` on most platforms) and authenticate once with a PAT, or switch to SSH.

## Every file shows as modified after cloning on a different OS

**Cause:** line-ending mismatch (CRLF vs. LF) between the repository's stored format and the local `core.autocrlf` setting.
**Fix:** see [../01-Git-Fundamentals/05-Git-Configuration.md](../01-Git-Fundamentals/05-Git-Configuration.md) for the correct `core.autocrlf` value per OS.

## Large file rejected by GitHub ("File exceeds GitHub's file size limit")

**Cause:** GitHub blocks files over 100 MB pushed via normal Git.
**Fix:** remove the file from the commit (and history, if already committed — via tools like `git filter-repo`), and use [Git LFS](https://git-lfs.com/) for large binary assets going forward.

## PR shows unrelated commits from another branch

**Cause:** the feature branch was created from an outdated or wrong base, or the base branch has diverged significantly.
**Fix:** rebase the feature branch onto the correct, current base: `git rebase main` (resolve any conflicts), then force-push with `--force-with-lease`.

## CI passes locally but fails in GitHub Actions

**Cause:** commonly an environment difference — missing environment variable/secret, different dependency versions, or a file excluded by `.gitignore` that the workflow needed.
**Fix:** compare the workflow's `runs-on` environment and steps against local setup; check `.gitignore` for accidentally excluded config files; confirm required secrets are configured (see [../08-GitHub-Actions/05-Secrets.md](../08-GitHub-Actions/05-Secrets.md)).

Related topics: [../07-Advanced-Git](../07-Advanced-Git/), [Glossary.md](Glossary.md)