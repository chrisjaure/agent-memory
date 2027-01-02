---
tags:
  - decision
status: accepted
---

# 2026-12-31: Isolated SilverBullet instance for this repo

Accepted. Canonical record: [ADR-0023](https://github.com/chrisjaure/agent-workspace/blob/main/docs/adr/0023-bundle-a-local-coordination-surface.md) in the agent-workspace repo.

Outcome: dedicated local container on port 3001 (127.0.0.1 only, own data and space), lifecycle manual via `mise run silverbullet`; space persists as a git clone of agent-memory, server data stays local.
