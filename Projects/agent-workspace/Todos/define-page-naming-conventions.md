---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Define page naming conventions

Depends on [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]] (rename behavior).

Current state: naming is mixed. Kebab-case under `Todos/`, date-prefixed under `Decisions/` and `Research/`, Title-case `Board`/`Protocol`, lowercase `index`. Upstream Threads use dated slugs (`Threads/YYYY-MM-DD-<slug>`).

Decide:

- Per-folder naming rules (slug style, date prefixes, capitalization), if uniform rules are even wanted across folders with different jobs.
- Rename procedure: what must update when a page is renamed (wikilinks, repo citations, `title` fields), given the identifier decision in [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]].

Out of scope: renaming existing pages (execution follows the decision as its own slice if wanted).

## Decision
Canonical text: [[Protocol]] (Page naming section).


Maintainer signoff 2027-01-01. ADR test run at signoff: no ADR, deferred until observed usage (per the decision recorded on [[Projects/agent-workspace/Todos/graduate-recording-protocol-to-repo-record]]).


Naming rules (applied in order; rules 1-2 are special cases of the default, plus one named special case):

1. **Chronological record folders** (`Research/`, `Decisions/`, and `Threads/` if adopted): `<YYYY-MM-DD>-<kebab-case-slug>` using the creation date. These folders are browsed as a log, and folder listings sort alphabetically, so the prefix is what makes a listing chronological. Both current record pages already conform.
2. **Work-item pages** (`Todos/`): `<kebab-case-slug>`, no date prefix. Task slugs function as identifiers: they are wikilink targets, parent-link values, and repo citation paths, and views group and sort by fields rather than by name. All 26 current task pages already conform.
3. **Default, all other pages:** Title Case human-readable names: every word capitalized, except minor joining words (articles and short prepositions, e.g. `with`, `of`) when not first or last. Examples: `Board`, `Protocol`, `AI Resources`, `Getting Started with Memory`. This covers shared root pages, per-project pages like `Projects/<project>/Board`, and new `Library/` pages (page name is for humans; Lua function names inside stay camelCase). The project segment itself stays kebab-case (`agent-workspace`), matching the repo basename by default.

Named special case: the space landing page is `index`. That is SilverBullet's front-page convention, kept as a deliberate exception to the Title Case default; renaming it would risk front-page behavior for a cosmetic gain.

Grandfathered, no style-only renames: folder index pages named after their folder (`Todos`, `Research`). The custom `Library/` pages have been renamed to the default form (`Library/Todo Chart`, `Library/Todo Index`), so `Library/` carries no exception. `Agents/` pages get no rule yet: keying is being redesigned under [[Projects/agent-workspace/Todos/finalize-coordination-protocol]], and a naming rule would pre-judge it.

Rename procedure (renames are proposal-gated under Protocol#Recording):

1. Search the space for every reference to the old name (body wikilinks and frontmatter links) and the repo for old-path citations (including `agent-memory` blob URLs). Record the list on the requesting task page.
2. Write the page content at the new name, then rewrite each inbound reference found.
3. Verify: new page lints and renders, repeat searches return zero old-name references, affected views (Board, Todos) still render the page correctly.
4. Only then delete the old page.

Never rely on a rename operation itself: the mechanisms probe recorded on [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]] verified that no path (MCP tools, space Lua, filesystem `mv`, copy+delete) rewrites wikilinks on rename, so step 2 is manual and mandatory. Grandfathered names are not renamed for style alone; a rename needs a functional reason (ambiguity, duplication, wrong folder).

## Resolution

Resolved 2027-01-01. Discharging change: this decision recorded on the page, plus the custom `Library/` pages renamed to the Title Case default form (`Library/Todo Chart`, `Library/Todo Index`) with inbound references rewritten and rendering verified. No other renames follow from this decision; existing conforming and grandfathered names stay. Permanent canonical home tracked by [[Projects/agent-workspace/Todos/graduate-rigor-decisions-to-protocol]]; until then this page is the only home.


