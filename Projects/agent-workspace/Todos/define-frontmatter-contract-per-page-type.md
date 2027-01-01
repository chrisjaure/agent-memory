---
tags:
  - todo
title: "Define frontmatter contract per page type"
status: open
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Define frontmatter contract per page type

Depends on both research slices.

Current inconsistencies to resolve per page type:

- `title` duplicates the H1 and the page name on every task page, and the [[Projects/agent-workspace/Todos]] table displays `p.title` while linking by page name: renaming one without the others drifts silently. Decide whether `title` exists at all, or is derived. (Upstream Threads use `displayName` for the same job.)
- Date fields have three names for similar jobs: `opened` (todo), `started` (research), `updated` (agent, hand-maintained). Built-in `created`/`lastModified` exist but reset on clone checkout (all 14 todos currently share one timestamp), so they cannot replace semantic `opened` for imported pages. Decide per field: semantic frontmatter vs built-in vs dropped.
- `status` vocabularies are implicit per type and mutually inconsistent: todo `open`/`done`, agent `active`/`blocked`/`idle`/`done`, research `active`, decision `accepted`, probe `probe`. Define the enum per type, or state explicitly that values are illustrative.
- Research pages reference their task by UUID in frontmatter (`todo: e8c53b30-...`) instead of a link; imported task bodies carry repo-relative links (`docs/research/...`) that do not resolve inside this space. Decide the link policy: wikilinks in-space, repo paths as plain text naming the repo.

Out of scope: encoding this contract as executable tag schemas (a conditional follow-on slice, created only if the decision goes that way) and agent page keying ([[Projects/agent-workspace/Todos/finalize-coordination-protocol]]).