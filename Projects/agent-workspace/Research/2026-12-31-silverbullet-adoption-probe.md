---
tags:
  - research
status: active
started: 2026-12-31
task: "[[Projects/agent-workspace/Todos/adopt-knowledge-surface]]"
---

# SilverBullet adoption probe (this repo)

Question: can a repo-local, isolated SilverBullet instance serve as (a) the surface where agents coordinate and persist state, and (b) a presentation surface for humans, better than plain repo Markdown?

## Prior record

- Research verdict (2026-12-13, in repo `docs/research/knowledge-surface.md`): a GUI over plain Markdown is needed beyond the terminal; SilverBullet observed in daily use in the maintainer's external notes.
- 2026-12-26 update in TODO [[Projects/agent-workspace/Todos/adopt-knowledge-surface]]: bundling evaluated and rejected (in-repo server too fiddly: container, first-boot seeding, port/volume ownership). Supported pattern became an opt-in MCP connector to a user-run server (`docs/guides/silverbullet-mcp.md`). Adoption TODO stayed open.

## What changed in this probe

`scripts/silverbullet.sh` encodes the previously fiddly parts: container create (127.0.0.1:3001 only), space seeding, first-run setup completion via API with a gitignored credentials file, and enabling MCP (off by default in v3). Project Pi config (`.pi/mcp.json`) reaches it; note this differs from the guide's `pi/mcp.json` pattern and needs reconciling.

## Evidence so far

- Connected: 7 MCP tools via codemode; OAuth grant persisted.
- Live board: agent status and decision query tables render; screenshot verified in the real editor.
- Write path verified (write/edit with revision guard).
- Headless blocker: `pi -p` cannot approve codemode calls (permission gate), so headless agents cannot use this surface today.
- Lifecycle is manual; no autostart. Persistence is local-disk only (`space/` gitignored, revisions disabled).

## Open questions

- Does encoding bootstrap in one script overturn the 2026-12-26 bundling rejection, or only for this maintainer's machine?
- Should research drafts live here and graduate to `docs/research/` (indexed, archived on resolution) as the record? Working hypothesis.
- Headless/subagent access: permission allowlist, direct exposure, or plain Markdown for that mode?

