# GitHub Pages

> GitHub Pages is a static site hosting service that serves content directly from a repository, typically from a designated branch or folder.

## Overview

GitHub Pages takes the contents of a repository (or a specific branch/folder within it) and serves them as a live website at a `github.io` URL (or a custom domain). It is designed for static content — HTML, CSS, JavaScript, and static site generator output — not server-side applications requiring a backend.

## Why It Matters

For documentation sites, project landing pages, and portfolios, Pages removes the need for separate hosting infrastructure: the same repository that stores the source can serve the built output, and both stay in sync automatically as the repository updates. This is particularly relevant to a documentation-focused repository like this one, which could be published as a browsable site via Pages rather than only being read as raw Markdown files on GitHub.

## Core Concepts

- **Source** — the branch and folder Pages serves from: commonly the root of a dedicated `gh-pages` branch, or the `/docs` folder of `main`.
- **Static site generators** — tools like Jekyll (natively supported by Pages), Hugo, or MkDocs that convert Markdown and templates into a full static site during a build step.
- **Custom domain** — Pages sites can be served from a custom domain instead of the default `github.io` subdomain, configured via a `CNAME` file and DNS records.
- **Build via Actions** — for generators not natively supported by Pages (Hugo, MkDocs, a custom static build), a GitHub Actions workflow can build the site and deploy the output to Pages automatically.

## How It Works

When Pages is enabled for a repository, GitHub either serves the specified branch/folder's files directly (for plain HTML or Jekyll, which GitHub can build natively) or deploys the output of a configured GitHub Actions workflow (for other generators). Every push to the source branch triggers a rebuild and redeploy, keeping the published site in sync with the repository automatically.

## Commands / Syntax

Pages configuration itself is done via repository settings, but the underlying mechanism is ordinary Git:

```bash
# Push to a dedicated gh-pages branch (common pattern for pre-built sites)
git switch --orphan gh-pages
git add .
git commit -m "Initial Pages deployment"
git push -u origin gh-pages

# Example GitHub Actions deploy step (in a workflow file)
# - uses: actions/deploy-pages@v4
```

Related topics: [08-GitHub-Actions](../08-GitHub-Actions/), [03-README.md](03-README.md)