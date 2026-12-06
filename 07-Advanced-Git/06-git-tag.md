# git tag (Advanced Usage)

> Beyond marking releases, tags support signing, verification, and precise historical referencing — operations relevant to security-conscious and large-scale projects.

## Overview

[04-GitHub/08-Tags.md](../04-GitHub/08-Tags.md) covers the basics of creating and pushing tags. This document covers the advanced end of tag usage: cryptographic signing for authenticity, and using tags as stable reference points for comparisons and automation.

## Why It Matters

For projects where provenance matters — verifying that a release genuinely came from a trusted maintainer and wasn't tampered with in transit or by a compromised account — lightweight, unsigned tags provide no guarantee. GPG-signed annotated tags provide cryptographic proof of who created a given tag, which downstream consumers (package managers, security-conscious users) can verify independently.

## Core Concepts

- **GPG-signed tags** — an annotated tag additionally signed with a GPG key, allowing anyone with the signer's public key to verify the tag was created by that specific key holder and hasn't been altered.
- **Tag verification** — the process of checking a signed tag's signature against a known public key.
- **Tags as comparison points** — because tags are fixed, they're ideal reference points for `git diff` and `git log` between two arbitrary releases, not just between branches.

## How It Works

Signing a tag requires a configured GPG key associated with the committer's identity. `git tag -s` creates the tag and signs it in one step; verification (`git tag -v`) checks the signature against the corresponding public key in the local GPG keyring. Unsigned annotated and lightweight tags carry no such guarantee — users with sufficient repository permissions may be able to create, update, or delete tags unless the repository has configured rules to restrict these actions. On GitHub, tag protection can be configured through Tag Rulesets, which allow repository administrators to control tag creation, updates, and deletions.

## Commands / Syntax

```bash
# Create a GPG-signed annotated tag
git tag -s v2.0.0 -m "Release 2.0.0"

# Verify a signed tag
git tag -v v2.0.0

# Compare two tagged releases directly
git diff v1.4.0 v1.5.0
git log v1.4.0..v1.5.0 --oneline

# List tags matching a pattern
git tag -l "v1.*"

# Check out the exact state of a tagged release (detached HEAD)
git switch --detach v1.5.0

# Configure GPG signing to happen automatically for all tags/commits
git config --global tag.gpgSign true
git config --global commit.gpgsign true
```

Related topics: [../04-GitHub/08-Tags.md](../04-GitHub/08-Tags.md), [../06-Professional-Git-Workflow/05-Semantic-Versioning.md](../06-Professional-Git-Workflow/05-Semantic-Versioning.md)