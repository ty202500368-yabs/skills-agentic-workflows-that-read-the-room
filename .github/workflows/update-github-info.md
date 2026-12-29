---
name: update-github-info
description: Propose concise, source-backed updates to the GitHub Info page.
intent: Keep the GitHub Info page useful with concise, source-backed updates from official GitHub news.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[github-info] "'
permissions:
  contents: read
  pull-requests: read
strict: true
model-routing: false
model: claude-sonnet-5
tools:
  edit: true
  web-fetch: {}
  github:
    mode: gh-proxy
    toolsets: [default]
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    allowed-files:
      - site/content/github-info.md
    max-patch-files: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch and review:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` only when a listed source supports a
useful, new update for GitHub Info's developer audience. Keep the content short
and practical, preserve relevant existing information, and cite the specific
source URL for every addition or changed claim. Do not infer details beyond the
sources.

If a required file or source cannot be read, use `report_incomplete` with the
missing item. If there is no well-supported, worthwhile change, make no edits
and use `noop` with a brief reason.

When the page changes, use the configured `create-pull-request` safe output to
open a pull request for Mona to review. Summarize the changes and include their
source links in the PR description. Do not write directly to the repository or
modify any other files.
