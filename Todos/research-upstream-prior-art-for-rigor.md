---
tags:
  - todo
title: "Research upstream prior art for rigor"
status: open
opened: 2027-01-01
parent: "[[Todos/memory-rigor]]"
---

# Research upstream prior art for rigor

One of two research slices that precede the rigor decisions; record findings with sources on this page before any dependent decision is taken.

Sources to examine:

- **Upstream implementations**: Zef's Threads and Agent Messaging libraries (see [[Todos/decide-adopting-threads-pattern]] for the thread summary), and other community agent-memory setups using SilverBullet as shared agent memory (schemas, linting, semantic search, mentions inbox as pollable queue).
- **This workspace's own record**: why UUIDs were introduced (ADR-0024), the retired `TODO.md` convention and its git history, what ADR-0023 already decided about this surface's scope, and the known limitations recorded in `docs/architecture.md` (including task identifiers resolving only while the server is up).
- **The maintainer's external notes space**: its existing conventions for schemas, linting, and search over agent memory, as prior art this space either adopts or deliberately diverges from. Note that space serves a different purpose (personal notes) and must not be reused as the store; conventions are the prior art, not the corpus.

Scope: findings and comparisons only. Adoption decisions live in the decision slices that cite this research.