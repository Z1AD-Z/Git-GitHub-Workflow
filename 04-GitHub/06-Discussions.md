# Discussions

> GitHub Discussions is a forum-style feature for open-ended conversation — questions, ideas, announcements — that doesn't fit the task-tracking model of Issues.

## Overview

Issues are designed around actionable, closeable work items: a bug, a feature request, a task. Discussions serve a different purpose: open-ended conversation that may never have a single "resolution" — design debates, Q&A, community announcements, or general feedback. GitHub introduced Discussions specifically because teams were misusing Issues for this kind of open-ended conversation, cluttering the task tracker.

## Why It Matters

Separating "things to do" (Issues) from "things to discuss" (Discussions) keeps a repository's issue tracker focused and actionable, while still giving a project a place for community engagement, Q&A, and design conversations that don't map cleanly onto a closeable task.

## Core Concepts

- **Categories** — Discussions are organized into categories (commonly: Announcements, Q&A, Ideas, General, Show and Tell), each with different behavior (Q&A supports marking an answer, for instance).
- **Answered/Unanswered** — in the Q&A category, a discussion can be marked with an accepted answer, similar to Stack Overflow.
- **Upvoting** — discussions and individual replies can be upvoted, surfacing the most relevant or popular ones.
- **Converting between Issues and Discussions** — GitHub allows converting an Issue into a Discussion (and vice versa) if it was miscategorized.

## How It Works

Discussions are enabled per-repository in settings and, like Issues, are stored by GitHub separately from the Git history — they are not part of a `git clone` and exist purely as platform metadata tied to the repository.

## Commands / Syntax

Discussions are primarily a web-UI feature; the GitHub CLI has limited but growing support:

```bash
# List discussions (requires the gh-discussions extension or API access)
gh api graphql -f query='
  query { repository(owner:"owner", name:"repo") {
    discussions(first: 10) { nodes { title url } }
  }}'
```

For most repositories, Discussions are created and managed directly through the web interface at `github.com/<owner>/<repo>/discussions`.

Related topics: [04-Issues.md](04-Issues.md), [../05-Collaboration/06-Open-Source-Contribution.md](../05-Collaboration/06-Open-Source-Contribution.md)