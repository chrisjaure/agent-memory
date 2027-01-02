---
tags:
  - todo
parent: "[[Projects/agent-workspace/Todos/memory-rigor]]"
status: done
opened: 2027-01-01
resolved: 2027-01-01
description: Move existing space pages under per-project root folders, add per-project and cross-project boards, and rewrite links; mechanics are copy, rewrite, delete, verify (no Lua rename exists).
---

# Migrate space pages under project root folders

**Problem:** all projects' agents inherit access to the one `memory` MCP server and its single space (maintainer-confirmed 2027-01-01), so the space needs project-specific root folders. The current flat layout (root-level `Todos/`, `Board`, `Research`, `Library/`) belongs to no project in particular, and flat pages from different projects would collide.

**Evidence**

- [[Projects/agent-workspace/Todos/research-silverbullet-mechanisms-for-rigor]]: the space Lua API has no rename/move function (`writePage`/`deletePage` exist); rename UI commands were not exercised headlessly. Migration is therefore copy to new path, rewrite wikilinks, delete old page, verify.
- [[Projects/agent-workspace/Todos/graduate-recording-protocol-to-repo-record]] decision record: move everything while migration is cheap; boards both per-project and cross-project.
- [[Projects/agent-workspace/Todos/define-page-naming-conventions]] owns the general rename procedure; this task is its first execution, not a substitute for that decision.
- Inventory (researcher, 2027-01-01): 122 pages total; project-relevant set is 26 `Todos/*` plus root pages, `Decisions/` (1), `Research/` (1), `Library/Todo Chart`+`Library/Todo Index`, `Agents/` (2, excluded above). `Library/Std` (80 pages) is upstream shipped content. Heaviest inbound targets: `Todos/memory-rigor` (19), `Protocol` (16), `Todos/finalize-coordination-protocol` (13), `Board` (9). Frontmatter wikilinks: only `parent` fields on `Todos/*` slices.
- Rename probe (worker, 2027-01-01): no mechanism rewrites wikilinks. MCP and Lua have no rename; UI rename commands hang headlessly (await prompt); filesystem `mv` and copy+delete both leave plain, aliased, and frontmatter links byte-identical (dangling). Migration mechanism is therefore writePage new path, rewrite referring pages preserving aliases, deletePage old, verify by search. Probe scratch pages cleaned up and verified gone.

**Open questions**

- Project discovery: folder name source for a session (repo directory basename? git remote name? ask root?). Collision and case rules.
- Placement of currently root-level shared pages: `Protocol`, `index`, `Research`, `Library` (executables/config). Which stay shared at root, which move under `Projects/agent-workspace/`?
- `Agents/` pages: excluded from this migration. Current `Agents/<role>` protocol is not maintainer-approved (see [[Projects/agent-workspace/Todos/finalize-coordination-protocol]]); do not move or rely on it until redesigned.
- Board mechanics: per-project board queries scoped to the project folder, plus the cross-project board at root. Does SLIQ scoping by folder prefix work, or do per-page `project` fields get introduced (frontmatter slice owns that call)?
- Repo citations of old page paths (e.g. `AGENTS.md`, guides) update in the same sweep.

**Status: executed 2027-01-01 (maintainer-approved placement). 30 pages moved under `Projects/agent-workspace/` (26 todos + index, decision, research index + probe, new per-project `Board`); root `Board` stays cross-project, `index`/`Protocol` shared at root. Deviation: `Library/Todo Chart` and `Library/Todo Index` did NOT move: lint proves scripts only run under root `Library/`, so they stay shared executables (their per-project scoping belongs to the frontmatter/project-field decision). Verification: old paths return not-found, key pages lint-clean, per-project Board decision query scoped via `p.name:startsWith(...)`. Repo citations updated in `AGENTS.md`, `TODO.md`, surface README, and wikilink test fixtures. Remaining open above: project-name source for new projects, `Agents/` redesign (separate). The global recording skill ([[Projects/agent-workspace/Todos/graduate-recording-protocol-to-repo-record]]) can now name final paths.**

## Resolution

Executed 2027-01-01 under the maintainer-approved placement (see Status above): 30 pages moved under `Projects/agent-workspace/`, per-project `Board` added, root `Board` kept cross-project, `Library/Todo Chart` and `Library/Todo Index` kept at root `Library/` (scripts only run there). Old paths verified gone; repo citations updated in `AGENTS.md`, `TODO.md`, `surfaces/silverbullet/README.md`, and `tests/wikilink-urls.test.ts`. Deferred items tracked elsewhere: project-name source for new projects, `Agents/` redesign in [[Projects/agent-workspace/Todos/finalize-coordination-protocol]].
