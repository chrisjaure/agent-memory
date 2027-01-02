---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
---

# Define memory-space rigor: IDs, tags, and frontmatter

Index only. This page records the problem and links the slices; it makes no decisions of its own. (It previously asserted an invented deliverable; that failure is now the first slice's subject matter.)

The coordination surface is adopted (PR #66 merged 2027-01-01), but its page conventions are seeding-era convenience, not decided rigor. Settle them before more pages accumulate conventions by copy-paste. This page is deliberately a task page without a UUID `id`, pending the identifier decision below. Scope boundary: [[Projects/agent-workspace/Todos/finalize-coordination-protocol]] owns agent-page keying, Decisions-page graduation, and where pane-facing usage lives; the rigor slices own identifiers, tags, frontmatter fields, naming, conversation patterns, and page lifecycle mechanics. Coordinate overlaps there, do not duplicate them here.

## Slices, in dependency order

First, because it governs how the rest get recorded:

- [[Projects/agent-workspace/Todos/define-recording-protocol-for-memory-pages]]: what a recorded task/page may assert vs must propose for approval. (Born from this page's own first draft inventing an unapproved deliverable.)

Research, preceding all decisions:

- [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]]: tag schemas, lint, templates, mentions, querying, rename/link behavior, as built into this space's SilverBullet.
- [[Projects/agent-workspace/Todos/research-upstream-prior-art-for-rigor]]: Zef's Threads/Agent Messaging libraries, community agent-memory setups, notes-space conventions, and this workspace's own record (ADR-0023/0024, `TODO.md` history).

Decisions:

- [[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]]: UUID `id` vs page-name identity.
- [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]]: title, date names, status vocabularies, link policy.
- [[Projects/agent-workspace/Todos/decide-tag-taxonomy-folder-vs-tag]]: folder vs tag canonicality, when a tag earns existence.
- [[Projects/agent-workspace/Todos/define-page-naming-conventions]]: per-folder naming rules and rename procedure.
- [[Projects/agent-workspace/Todos/graduate-rigor-decisions-to-protocol]]: permanent canonical home for the settled rigor decisions (tracked alongside the finalize rewrite).
- [[Projects/agent-workspace/Todos/decide-adopting-threads-pattern]]: adopt, defer, or reject upstream Threads.

## Conditional follow-on slices

Created only if their predecessor decision goes that way; not tasks yet:

- Tag-schema encoding in Library `tag.define` definitions, if the frontmatter/tag decisions choose executable schemas.
- Threads implementation (Library import, identities, grants), if Threads are adopted.
- Execution sweeps (repo citation updates, page renames, migrations), sized and scoped at decision time, with maintainer approval.
- [[Projects/agent-workspace/Todos/migrate-space-pages-under-project-root-folders]]: activated 2027-01-01 (maintainer decision: move everything under project root folders while cheap).
- [[Projects/agent-workspace/Todos/graduate-recording-protocol-to-repo-record]]: activated by maintainer direction 2027-01-01 (the provisional protocol has no consumer path until it graduates); created as a task rather than left conditional.

## Resolution

Resolved 2027-01-01. Slices discharged: recording protocol (canonical in [[Protocol]]#Recording, mechanics in the memory-use skill), task identifiers, frontmatter contract, page naming, tag taxonomy (text provisional in [[Protocol]] Page tags), space migration under project folders, graduate-rigor-decisions (canonical sections in [[Protocol]]), finalize-coordination-protocol, and graduate-recording-protocol (no ADR; outcome recorded on that page). The lifecycle slice was removed by maintainer direction. The Threads decision was promoted to a top-level task ([[Projects/agent-workspace/Todos/decide-adopting-threads-pattern]]) and remains open.
