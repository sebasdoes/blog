---
title: Hello Quartz
date: 2026-12-21
description: The first post, and the reference for the frontmatter conventions used in this vault.
tags:
  - meta
  - quartz
draft: false
---

Every post on this site is a Markdown note in `content/`, written and maintained in Obsidian. Publishing is controlled entirely by frontmatter.

## Frontmatter reference

```yaml
---
title: A Post          # optional; falls back to the filename
date: 2026-12-21       # sort order, sitemap, RSS
description: One-liner used for link previews and meta tags. Write it.
tags: [quartz, selfhosting]
draft: false           # true = not published; flip this to ship a post
permalink: my-post     # optional: publish at /my-post regardless of folder/file name
aliases: [old-name]    # optional: old names redirect here after a rename
shortlink: true        # optional: opt-in short address /s/<id> with a copy button
comments: true         # optional: only shows a comment section once comments are enabled
---
```

## Rules that keep publishing boring

- Only notes under `content/` are built at all. The `templates/` and `private/` folders are excluded in `quartz.config.yaml`, so templates and scratch notes never ship.
- The `draft: true/false` flag is the publish switch. Draft posts are not just hidden — they are left out of the build list entirely, so nothing about their content leaks into the sitemap or RSS feed.
- Frontmatter must be valid YAML. A broken frontmatter fails the build with an error naming the file — intentionally. Bad metadata fails in CI instead of silently publishing something wrong.
- Obsidian maps inline `#tags` into the same tag system the site publishes, so in a published note every inline tag is a public tag. Keep personal tags out of published notes.

## What the pipeline does

On every push to `main`, the `quartz-community/action` GitHub Action checks out the newest Quartz 5 release, installs the plugins from `quartz.config.yaml`, builds the site, and deploys it to GitHub Pages. This repository contains no Quartz code — it only holds notes and configuration.
