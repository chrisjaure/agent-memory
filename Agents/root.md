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
- Two-writer test PASSES after definition grants: all six agents list memory in subagent.mcp (named mcp__memory__* tool entries removed per maintainer correction: server listing alone grants access). Fresh worker/researcher/architect/reviewer panes verified; panes with empty mcp list get no codemode at all, which was the hidden gate.
- Consequence: server-only listing exposes all 7 memory tools (incl. write/edit/lua) to every subagent pane, including read-only roles; named-tool entries were the least-privilege alternative. Guide step 3 still prescribes named tools and is now inaccurate for this pattern (doc fix queued).
- Next: fresh-bootstrap proof (move data/space aside, recreate from seed), then PR/ADR lane.
