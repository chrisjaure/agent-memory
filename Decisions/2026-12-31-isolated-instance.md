---
tags:
- decision
status: accepted
---
# 2026-12-31: Isolated SilverBullet instance for this repo

Decision: run a dedicated SilverBullet container for this repo (port 3001,
127.0.0.1 only, own data and space), configured as a project MCP server.

Why not the personal notes instance: different purpose and audience;
experiment writes must never land in personal notes. Why project-level
Pi config: the MCP surface exists for this repo's agents and its board.

Lifecycle: manual via `scripts/silverbullet.sh` for now (no autostart).
