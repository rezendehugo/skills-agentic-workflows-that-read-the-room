---
name: update-github-info
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    max: 1
    title-prefix: "[Mona] "
    draft: false
---

# Update GitHub Info

Keep Mona's GitHub Info content current using recent official GitHub Blog, Changelog, and Awesome Copilot workflows.

## Instructions

1. Read `notes/mona-notes.md` and follow its editorial guidance.
2. Read the current `site/content/github-info.md` before editing it.
3. Use the `web-fetch` tool to fetch `https://github.blog/latest/`, `https://github.blog/changelog/`, and `https://awesome-copilot.github.com/workflows/`.
4. Choose recent, useful updates or workflows that help developers learn GitHub faster. Verify titles, dates, and details against the fetched pages; do not infer or invent facts.
5. Update only `site/content/github-info.md`. Preserve its existing themes and Markdown structure. Keep each summary short and practical, and include a `Source:` line with the direct GitHub Blog, Changelog, or Awesome Copilot workflows URL for every item based on those sources.
6. Open one pull request for Mona to review, describing the content changes and linking the sources. Use the configured `create-pull-request` safe output; never write directly to `main` or use another write mechanism.

If the fetched pages contain no suitable new information, leave the content unchanged and do not open an empty pull request.