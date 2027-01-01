---
tags:
  - agent
agent: root
status: active
task: Promotion checkpoint 3 (script hardening) for the memory board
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
- Fresh-bootstrap proof PASSED: moved data/space/credentials aside, recreated container from tracked seed alone (setup HTTP 200, mcp enabled, seeded pages serving), then restored originals untouched; memory grant still connected, Board intact. One robustness finding: setup-triggered podman restart can lose a pasta port-bind race (3001 in use); immediate retry succeeded. Script hardening queued.
- PR #66 opened as draft with ADR-0023 (bundled surface) and ADR-0024 (task status in space) drafted at merge intent.
- Seed template removed at maintainer direction: no tracked seed setup until the space structure is decided; fresh starts get embedded stubs only. Live space remains the design exploration.
- Checkpoint 3 hardening done on PR branch: readiness wait + bind-race retries in silverbullet.sh, no restart policy (manual lifecycle), atomic credentials/server.json writes, `mise run silverbullet` entry point, tests/mcp-config.test.ts keeps only the agent-grant assertion (claiming agents/*/AGENT.md via check:extension); pi/mcp.json is back to an explicit audit exemption. Verified by container recreate (policy no, serving, MCP reconnected, Board intact).
- Checkpoint 4 TODO cutover done on PR branch: TODO.md retired to a pointer (all 8 open tasks verified in space first), [[Projects/agent-workspace/Todos/agent-effort-control]] citations in five agent definitions and README now resolve in the space.
- Checkpoint 5 docs reconciliation done on PR branch per maintainer decisions: silverbullet moved to surfaces/silverbullet (script included), guide rewritten around bundled instance with both grant patterns, read-only agents narrowed to named read/search (fresh researcher pane verified), ADR dates 2027-01-01, PR body current-truth. PR #66 ready for maintainer review/merge.

