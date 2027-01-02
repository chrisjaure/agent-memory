---
tags:
  - todo
status: done
opened: 2027-01-01
resolved: 2027-01-01
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
---

# Graduate rigor decisions to a permanent canonical home

Problem: settled rigor decisions currently live only on their done slice pages ([[Projects/agent-workspace/Todos/decide-task-identifiers-uuid-vs-page-name]], [[Projects/agent-workspace/Todos/define-frontmatter-contract-per-page-type]], [[Projects/agent-workspace/Todos/define-page-naming-conventions]]; tag taxonomy when decided). Done pages drop out of open views, so a future agent creating pages must know to follow the [[Projects/agent-workspace/Todos/memory-rigor]] links to find the rules. Naming slice maintainer signoff (2027-01-01) accepted this only with the permanent-home question tracked here.

Precedent: the recording protocol's canonical text lives in [[Protocol]] (Recording section) with the slice page reduced to a pointer, and mechanics in the `memory-use` skill.

Decide (maintainer's call, at execution):

- Canonical home for the rigor rule text: recommended [[Protocol]] page, alongside the Recording section, with each slice page keeping the decision rationale and pointing at the canonical text.
- Alternative: repo record. ADR-0023 says the space is not a record system and durable decisions graduate into the repo, but these rules are space-wide across projects, which argues against a single repo record.

Maintainer direction (2027-01-01): future decision slices promote canonical text to a permanent home at signoff instead of only recording it on the todo (now in Protocol#Recording). This todo therefore covers only the already-settled decisions (identifiers, frontmatter, naming); its execution can land with the Protocol rewrite under [[Projects/agent-workspace/Todos/finalize-coordination-protocol]] or ahead of it at maintainer discretion.

Completion: canonical text present in the chosen home, each settled slice page points at it, and this page records where it landed.

## Resolution

Resolved 2027-01-01. Canonical text landed in [[Protocol]] sections Identifiers, Page frontmatter, and Page naming during the Protocol finalize rewrite; each settled slice page now points at its section. Tag taxonomy was already canonical as Protocol Page tags.
