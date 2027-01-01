---
tags:
  - todo
id: a9bc2321-1d40-40a3-b08c-83f3def880a0
title: "Agent primitive"
status: done
opened: 2026-12-11
resolved: 2026-12-20
---

# Agent primitive

Pi has no concept of agents (harness with isolated context and specialized instructions that can communicate with other agents), but agents have become a primitive compositional element in today's ecosystem used to unlock more capabilities. There are plugins for Pi but they seem to bake in a lot of assumptions, for example, around specific agents or agent coordination. It also adds a lot of complexity in terms of UI. I can get by without one, but then I become a meatbag transmitting messages between Pi sessions. A simple solution needs more thought to define attributes of a good primitive and nothing more.

## Resolution

Resolved by `0abce6a` ("feat(agents): agent primitive, launcher, and receiver (slices 1-6) (#4)"), with follow-ups `5f8797e`, `812741e`, `8077f62`, `b70c26b`, `8f99106`, `7c0c125`, plus delegate_agent hardening in `0d7ccb4`, `d1b6655`, `b4951ad`, `235ffe8`. Retired by `6e72aad`. The separate agent effort control task remains open.

---

Imported from `TODO.md` git history on 2026-12-31 (entry removed when resolved).
