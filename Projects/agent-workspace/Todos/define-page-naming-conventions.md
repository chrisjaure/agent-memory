---
tags:
  - todo
status: open
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Define page naming conventions

Depends on [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]] (rename behavior).

Current state: naming is mixed. Kebab-case under `Todos/`, date-prefixed under `Decisions/` and `Research/`, Title-case `Board`/`Protocol`, lowercase `index`. Upstream Threads use dated slugs (`Threads/YYYY-MM-DD-<slug>`).

Decide:

- Per-folder naming rules (slug style, date prefixes, capitalization), if uniform rules are even wanted across folders with different jobs.
- Rename procedure: what must update when a page is renamed (wikilinks, repo citations, `title` fields), given the identifier decision in [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]].

Out of scope: renaming existing pages (execution follows the decision as its own slice if wanted).

## Proposal

Status: proposal, awaiting maintainer signoff

Naming rules by folder (existing conforming pages keep their names; no renames follow from this decision alone):

- **Identity:** the full page path is the identifier (settled by [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]]), so names are chosen once; a rename is a migration, not an edit.
- **Project segment:** `Projects/<project>/` uses a kebab-case project name, defaulting to the repo directory basename where no project folder already establishes a name.
- **Todos:** `Todos/<kebab-case-slug>`, no date prefix and no capitalization. Dates live in frontmatter (`opened`/`resolved`), and views sort and group by fields, so the name only needs to say what the work is. All 26 current task pages already conform.
- **Research and Decisions:** `<YYYY-MM-DD>-<kebab-case-slug>` (creation date by convention). These folders hold dated records browsed chronologically, so the prefix earns its place there even though fields also carry dates. Both current pages already conform.
- **Folder index pages** are named after their folder (`Todos`, `Research`); the space landing page stays `index`.
- **Shared root pages** grandfather current forms (`Board`, `Protocol`, `index`, `AI Resources`). New root pages are rare (project folders are the default) and take Title Case human-readable names.
- **Library/** executable pages grandfather the TitleCase-concatenated names (`TodoChart`, `TodoIndex`); system pages under `Library/Std/` are untouched. New Library pages follow the existing TitleCase-concatenated form.
- **Agents/:** no naming rule yet. Keying is being redesigned under [[Projects/agent-workspace/Todos/finalize-coordination-protocol]], and a naming rule here would pre-judge it.

Rename procedure (renames are proposal-gated under Protocol#Recording):

1. Search the space for every reference to the old name (body wikilinks and frontmatter links) and the repo for old-path citations (including `agent-memory` blob URLs). Record the list on the requesting task page.
2. Write the page content at the new name, then rewrite each inbound reference found.
3. Verify: new page lints and renders, repeat searches return zero old-name references, affected views (Board, Todos) still render the page correctly.
4. Only then delete the old page.

Never rely on a rename operation itself: the mechanisms probe recorded on [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]] verified that no path (MCP tools, space Lua, filesystem `mv`, copy+delete) rewrites wikilinks on rename, so step 2 is manual and mandatory. Grandfathered names are not renamed for style alone; a rename needs a functional reason (ambiguity, duplication, wrong folder).
