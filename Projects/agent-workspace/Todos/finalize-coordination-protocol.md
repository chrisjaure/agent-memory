---
tags:
  - todo
id: 73e4172e-bdfc-428b-aff3-bda6c79b297c
title: "Finalize coordination-space Protocol"
status: open
opened: 2027-01-01
---

# Finalize coordination-space Protocol

The in-space [[Protocol]] page is trial-era working text, deliberately not finalized (maintainer decision 2027-01-01 while adopting the surface in PR #66). Finalize it before treating it as settled protocol. Open questions:

- **Agent status page keying**: maintainer does not approve the current `Agents/<role>` protocol (trial-era, never approved, 2027-01-01); it needs redesign, not just keying alignment, before anything relies on it. repo docs say one page per role under `Agents/<role>` (current pages: `Agents/root`, `Agents/worker`), while Protocol says one page per agent instance. Two concurrent same-role sessions would write the same page under role keying. Pick one convention and align `AGENTS.md`, the surface README, and this page.
- **Durable decisions**: Protocol tells agents to create `Decisions/` pages and says durable decisions graduate to repo records "as described below", with nothing below its Scope section. ADR-0023 says the surface is not a record system and durable decisions graduate into the repo; `AGENTS.md` was aligned to that wording, Protocol was not. Decide what a Decisions page is (working note that must graduate) and say where graduation lands.
- **Stale trial narrative**: Protocol and agent pages still carry checkpoint and draft-PR narration from the adoption trial ("checkpoint 3 hardening done on PR branch", "PR #66 draft", next-step lines). Rewrite as current truth when finalizing; script-path mentions were already updated mechanically during the surfaces/ move.
- **Pane-facing tool usage**: basic `memory` tool usage belongs here once finalized (panes call via `codemode`; `read`/`search` take `space: agent-workspace` for the bundled instance; read-only roles are not granted `help`, so they pass the space name directly). Interim note lives in the repo connector guide (docs/guides/silverbullet-mcp.md, step 3).

Note (2027-01-01): [[Protocol]] now hosts the Recording section (the recording protocol graduated there); that section is live guidance even though the rest of Protocol remains trial text under this slice.

Until this closes, treat Protocol as guidance under revision, not settled contract.
