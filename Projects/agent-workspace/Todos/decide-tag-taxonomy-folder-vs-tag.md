---
tags:
  - todo
status: open
opened: 2027-01-01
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

## Proposal

Status: proposal, awaiting maintainer signoff

1. **Folder and tag have different jobs; neither alone is the type system.** The folder is the page's one location: human navigation in Space Tree (first-class in current SilverBullet), project ownership under `Projects/<project>/`, and part of path identity under the naming decision. The tag is machine classification: membership queries across folders and projects, which is how the shared `Board` aggregates every project's todos in one query and how per-project views scope within the tag set. For authored content pages the two must agree (a `todo`-tagged page lives under its project's `Todos/`); disagreement is a defect to repair, because each consumer trusts its own axis (views read tags, the tree reads location). Folders are therefore not merely presentational on current SilverBullet.
2. **Tags emerge from use, then get formalized.** A tag may be introduced at the moment a real distinction is needed for an actual page; it earns permanence when a second instance or a query consumer appears. Pre-creating tags ahead of any use is rejected: that is pre-designed structure, the failure mode incremental formalization exists to avoid. Mirroring the folder alone does not justify a tag, and a tag whose consumers are removed gets retired. Creating tags is already proposal-gated under Protocol#Recording; this adds the timing rule: formalize after a desire path is worn, not before.
3. **Existing type tags keep earning their place:** `todo`, `agent`, `research`, and `decision` are all queried by live views (including `decision`, which the boards query despite having one page today). Future type tags follow the same pattern: lowercase singular type name, introduced with their first real use and defined by the page type's contract slice when views or field queries actually arrive, not before.
4. **Object tags are removed:** `protocol`, `todo-index`, `research-index`, and `board` identify specific singleton pages that have stable names (`Protocol`, `Todos`, `Research`, `Board`) and no query consumers. They fail rule 2 and are stripped at adoption. Untagged is a valid default for landing and human pages (`index`, `AI Resources`) and for `Library/` executable pages.
5. **State is not a tag.** Where a page type has a status field (`todo` status), state lives there, never as ad hoc tags. Multiple tags on one page are allowed only when each tag independently passes rule 2 for that page.
6. **Formalize in levels, last level only when earned.** Tag first; frontmatter fields only when a query demonstrably needs to filter, group, or sort by that attribute; executable tag schemas last, only when repeated invalid values or a concrete autocomplete/validation payoff is observed. Each level requires the previous level to be demonstrably insufficient.
7. Upstream system tags (`meta/*` under `Library/`) are untouched and out of scope, as are executable tag schemas (follow-on as previously scoped, now gated by rule 6).

On signoff, per the current promotion rule: the canonical text above goes into [[Protocol]], the five object tags are stripped (`Protocol`, `Todos`, `Research`, and both `Board` pages), this page keeps the rationale and points at the canonical text, and the strip is verified by re-querying tag counts and confirming the Board and index pages still render (they query `agent`/`decision`, not `board`).


