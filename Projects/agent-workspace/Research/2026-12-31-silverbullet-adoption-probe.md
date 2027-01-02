---
tags:
  - research
status: archived
started: 2026-12-31
resolved: 2027-01-01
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

## Resolution

Resolved 2027-01-01 with [[Projects/agent-workspace/Todos/adopt-knowledge-surface]] (maintainer signoff). Answer: yes, for this workspace. Scripted bootstrap in `surfaces/silverbullet/silverbullet.sh` overturned the 2026-12-26 bundling rejection; adoption is recorded in ADR-0023/0024 (PR #66), and the live Boards/Todos chart presented agent-recorded workspace knowledge to the maintainer in rendered form. The remaining probe questions are accepted limitations in ADR-0023 consequences, not open adoption blockers: manual lifecycle, fresh-instance seeding (stub pages until populated from the `agent-memory` clone), and the headless codemode approval gate. Research drafts generally graduate to `docs/research/` as the durable record, per the space Protocol. Exception by maintainer direction (2027-01-01): the knowledge-surface research snapshot was moved into this space as [[Projects/agent-workspace/Research/2026-12-12-malleable-knowledge-surface]] instead of being deleted/archived from the repo.

