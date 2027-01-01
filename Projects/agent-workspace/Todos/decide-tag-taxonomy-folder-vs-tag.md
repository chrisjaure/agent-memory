---
tags:
  - todo
title: "Decide tag taxonomy: folder vs tag"
status: open
opened: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Decide tag taxonomy: folder vs tag

Depends on both research slices.

Current state: tags mostly duplicate the folder a page sits in, or exist exactly once. `todo` (14 pages, all under `Todos/`), `agent` (2, under `Agents/`), `decision` (1, under `Decisions/`), `research` (1, under `Research/`), plus singletons `board`, `protocol`, `todo-index`, `research-index`, `mcp-probe`. Meanwhile `index` and [[Library/TodoChart]] carry no tags at all, and `Library/Std/` holds 80 system pages outside the convention. Tagging is currently "tag what was seeded", not a taxonomy.

Decide:

- Folder vs tag as the type system: is `Todos/` the namespace and `todo` redundant, or are tags the query mechanism and folders presentational? Queries today use `index.pages("todo")` etc., so state which is canonical if they ever disagree (page moved, tag forgotten).
- When a tag earns its existence: queried by a live table/schema, cross-folder classification, or a state-machine vocabulary. Singleton-object tags (`board`, `protocol`, index pages) presumably fail that bar; say so or justify them.
- Whether this space wants general surface guidance for future page types (what to tag, what to leave untagged), beyond the current types.

Out of scope: executable tag schemas (conditional follow-on, after [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]]).