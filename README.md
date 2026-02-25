# Lightweight Landing

Performance-first personal landing page and blog built with Astro.

## Stack

- Astro (static output)
- Markdown content collections
- RSS + sitemap integrations
- Bun as package manager/runtime

## Run locally

```bash
bun install
bun run dev
```

## Build

```bash
bun run build
bun run preview
```

## Write a post

1. Add a file in `src/content/blog/` with `.md` extension.
2. Include required frontmatter:

```md
---
title: Your title
description: One sentence summary
date: 2026-02-25
tags:
  - topic
draft: false
---
```

3. Commit and deploy.

## Customize identity

- Update site metadata and social links in `src/data/site.ts`.
- Set production URL with `SITE_URL` environment variable.
