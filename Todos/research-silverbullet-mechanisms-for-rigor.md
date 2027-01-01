---
tags:
  - todo
title: "Research SilverBullet mechanisms for rigor"
status: open
opened: 2027-01-01
parent: "[[Todos/memory-rigor]]"
---

# Research SilverBullet mechanisms for rigor

One of two research slices that precede the rigor decisions; record findings with sources on this page before any dependent decision is taken.

Questions:

- The built-in Tags-and-Schemas skill: what `tag.define` schemas actually enforce (required fields, types, enums), how linting surfaces violations, and where schemas canonically live (Library code vs page prose).
- The Templates skill: whether page templates exist for our page types and what creating one would change.
- The Mentions skill: mention indexing, inbox retrieval, and behavior for identities, including who can be mentioned and resolved by whom.
- The Querying skill: what queries can select on (tags, frontmatter, built-in fields such as `created`/`lastModified`), and the limits already observed in this space (SLIQ projection deduplication, Lua pattern quirks).
- Whether SilverBullet offers rename/link maintenance for wikilinks when a page moves or is renamed, since several rigor decisions lean on page names as identifiers.

Scope: mechanisms as they exist in this space's SilverBullet version, verified live where cheap. Upstream project conventions and other spaces' prior art belong to [[Todos/research-upstream-prior-art-for-rigor]].