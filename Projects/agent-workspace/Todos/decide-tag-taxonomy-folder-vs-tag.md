---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Decide tag taxonomy: folder vs tag

Depends on both research slices.

Current state: tags mostly duplicate the folder a page sits in, or exist exactly once. `todo` (14 pages, all under `Todos/`), `agent` (2, under `Agents/`), `decision` (1, under `Decisions/`), `research` (1, under `Research/`), plus singletons `board`, `protocol`, `todo-index`, `research-index`, `mcp-probe`. Meanwhile `index` and [[Library/Todo Chart]] carry no tags at all, and `Library/Std/` holds 80 system pages outside the convention. Tagging is currently "tag what was seeded", not a taxonomy.

Decide:

- Folder vs tag as the type system: is `Todos/` the namespace and `todo` redundant, or are tags the query mechanism and folders presentational? Queries today use `index.pages("todo")` etc., so state which is canonical if they ever disagree (page moved, tag forgotten).
- When a tag earns its existence: queried by a live table/schema, cross-folder classification, or a state-machine vocabulary. Singleton-object tags (`board`, `protocol`, index pages) presumably fail that bar; say so or justify them.
- Whether this space wants general surface guidance for future page types (what to tag, what to leave untagged), beyond the current types.

Out of scope: executable tag schemas (conditional follow-on, after [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]]).

## Evidence (measured 2027-01-01, supersedes the seeding-era counts in Current state above)

Tag counts over all non-`Library/Std/` pages: `todo`=27 (exactly the task pages under `Projects/*/Todos/`), `agent`=2, `board`=2, `decision`=1, `research`=1, `protocol`=1, `todo-index`=1, `research-index`=1, `meta/*`=4 (upstream system pages). Untagged: `index`, `AI Resources`, `Library/Todo Chart`, `Library/Todo Index`.

Live query consumers, scanned from page code (`pages("...")` occurrences outside examples): `todo` is queried by `Library/Todo Chart` and `Library/Todo Index`; `agent` and `decision` by `Board`, `Projects/agent-workspace/Board`, and `index`; `research` by `Projects/agent-workspace/Research`. No page queries `board`, `protocol`, `todo-index`, or `research-index`.

Guidance considered: Zef Hemel, [Incremental Formalization in Note Taking](https://no.silverbullet.md/incremental-formalization) (SilverBullet author; philosophy essay aimed at personal notes, so directional rather than evidence about agent coordination). Core points adopted here: start free-form and codify patterns only as they emerge (desire paths); SilverBullet originally had no file tree, but current 3.0.x ships Space Tree navigation (this space runs 3.0.1), and its Finding Content guide frames a folder as a page's one location and tags as multiple categories; formalize in levels (tag, then frontmatter fields when queries need an attribute, then tag schemas last). Our surface differs from personal notes in that views are load-bearing for multi-agent coordination, which justifies formalizing exactly where views already consume structure, and no further.

## Decision [sectionStatus: provisional]

Maintainer signoff 2027-01-01 to try the taxonomy in practice and adapt it.

Canonical text promoted to the Page tags section of [[Protocol]], marked provisional there with its amendment rule and review triggers. Object tags stripped at promotion (`protocol`, `todo-index`, `research-index`, `board` on five pages); verified by re-query: `todo`, `agent`, `research`, and `decision` counts unchanged and still queried by their views.

Adaptation happens by amending the [[Protocol]] Page tags section in place. Closed 2027-01-01 by maintainer direction: the taxonomy is adopted in practice, so this page is no longer the trial tracker.

## Resolution

Closed 2027-01-01. Canonical rules live in the Page tags section of [[Protocol]]; object tags stripped at promotion the same day; taxonomy kept in practice by maintainer direction.

