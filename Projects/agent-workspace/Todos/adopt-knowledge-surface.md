---
tags:
  - todo
status: done
opened: 2026-12-21
resolved: 2027-01-01
---

# Adopt a malleable knowledge surface into the workspace

Research done 2026-12-12/13: [malleable knowledge surface](docs/research/knowledge-surface.md). The definition scope is complete (confirmed use cases and constraints, scored pilots, bounded verdict: a GUI over plain Markdown files, complementary to the terminal, with SilverBullet as the observed candidate in the maintainer's external notes). At that point adoption into this workspace was not done: no surface was pinned, launched, or vendored here, and the corpus/tool/launch choices were still open. Deferred until picked up deliberately (picked up 2026-12-31; resolved 2027-01-01, see Resolution).

Update 2026-12-26: bundling evaluated and rejected at the time (in-repo server too fiddly: container, first-boot seeding, port/volume ownership); an opt-in MCP connector to a user-run SilverBullet server was the interim pattern (see [Connect Pi to a SilverBullet knowledge space over MCP](docs/guides/silverbullet-mcp.md)). Superseded 2026-12-31/2027-01-01 below: scripted bootstrap overturned the bundling rejection for this workspace.

## Resolution

Resolved 2027-01-01 by maintainer signoff, after a live test of the adopted surface. The bundled repo-local SilverBullet instance (`surfaces/silverbullet/`, ADR-0023/0024, PR #66) is this workspace's malleable knowledge surface: agents record tasks, decisions, and working research state as plain Markdown pages in this space, and the maintainer reads them back as live rendered views (Board decision tables; the Todos page chart and grouped lists computed from page frontmatter with no rebuild or commit). Corpus, tool, and launch choices left open above are thereby settled: workspace pages in this space, SilverBullet bundled in-repo, manual lifecycle via `mise run silverbullet`.

Durable decisions and concluded research still graduate into repo records (ADR-0023); this surface holds working state, not the permanent record. Accepted limitations, recorded in ADR-0023 consequences, do not block adoption: manual lifecycle with no autostart, a fresh instance seeded only with stub pages until populated from the `agent-memory` clone, and headless `pi -p` sessions unable to approve codemode calls. The 2026-12-12/13 research snapshot is the dated record behind the adoption; per maintainer direction it was moved into this space as [[Projects/agent-workspace/Research/2026-12-12-malleable-knowledge-surface]] (2027-01-01), not deleted to git history.

---

Imported verbatim from `TODO.md` on 2026-12-31. Repo-relative links in the body refer to the agent-workspace repo, not this space.

