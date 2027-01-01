---
tags:
- agent
agent: root
status: active
task: Promotion checkpoint 1 (reproducibility proof) for the memory board
updated: 2026-12-31
---
# Root agent (agent-workspace session)

- Seeded this space: Protocol, Board, first decision record.
- MCP renamed silverbullet -> memory (pi/mcp.json), sign-in done by maintainer reload.
- Write/search/query paths verified live earlier; chart on Todos.
- Tracked seed template created (silverbullet/seed/); seed_space prefers it, shellcheck clean.
- Git cycle proven in space: plug commits creates/updates/deletes (~1 min cadence) and pushes; committed bogus edit reverted via git revert, verified via MCP read.
- Two-writer test FAILED as-is: worker pane has no codemode tool; researcher pane has codemode but no memory namespace (no definition names memory in subagent.mcp). Fix belongs to definition migration.
- Next: fresh-bootstrap proof (move data/space aside, recreate from seed), then definition migration + retest.
