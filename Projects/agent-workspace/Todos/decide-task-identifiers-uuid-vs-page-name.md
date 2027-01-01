---
tags:
  - todo
title: "Decide task identifiers: UUID vs page name"
status: open
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Decide task identifiers: UUID vs page name

Depends on both research slices: [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]] and [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]].

Current state: 11 of 14 task pages carry a UUID `id`; the 3 pre-UUID seeded tasks have none, so the field is already optional in practice. Nothing queries by `id` today (the [[Projects/agent-workspace/Todos]] tables and [[Library/TodoChart]] select name/title/status/dates), yet citations still use UUIDs: the research probe page references its task as `todo: e8c53b30-...` in frontmatter, [[Projects/agent-workspace/Todos/scheduling-primitive]] mentions `66a9f309-...` in prose, and repo documents cite short UUIDs (e.g. `996319e6` in five agent definitions; `e8c53b30` in `docs/personas.md`, `docs/malleability-slope.md`, `docs/architecture.md`). Repo-side citations cannot use wikilinks, and `docs/architecture.md` records that UUID citations resolve only while this server is up. Upstream prior art (Threads) identifies pages by dated slug name, with no UUIDs.

Decide:

- Drop `id` entirely: in-space references are wikilinks (`[[Projects/agent-workspace/Todos/agent-effort-control]]`), repo references cite the page path as text. Requires verifying what a page rename does to wikilinks in this space (see the mechanisms research slice).
- Keep `id` only as an external citation key for repo documents, with a rule that in-space references always use wikilinks (replace the UUID-valued frontmatter/prose references above).
- Keep both with distinct jobs, and state the jobs explicitly.

Out of scope here: executing any repo citation sweep (a follow-on slice created only after this decision), and page naming rules ([[Projects/agent-workspace/Todos/define-page-naming-conventions]]).