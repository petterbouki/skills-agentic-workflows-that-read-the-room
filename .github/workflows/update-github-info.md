---
name: update-github-info
description: Draft practical GitHub website updates from official GitHub news for Mona to review.
intent: Keep the GitHub Info website current with concise, source-backed updates while requiring human review.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[Mona] "
    draft: true
    allowed-files:
      - site/content/github-info.md
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
---

# Update Mona's GitHub Info Website

Read `notes/mona-notes.md` and use it to guide the editorial style.

Fetch these official sources:

- `https://github.blog/latest/`
- `https://github.blog/changelog/`
- `https://awesome-copilot.github.com/workflows/`

Review the current `site/content/github-info.md` and update it with concise, practical GitHub guidance based on recent GitHub Blog, GitHub Changelog, and Awesome Copilot workflows content. Mention the source whenever a change comes from any of these sources. Preserve the existing structure and editorial angle unless a change clearly improves it.

Use `safe-outputs` with `create-pull-request` to open a pull request for Mona to review. Do not write directly to `main`. Limit changes to `site/content/github-info.md`.

If the sources do not provide a meaningful, well-supported update, use `noop` with a brief reason instead of creating a pull request.
