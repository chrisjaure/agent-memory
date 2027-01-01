---
tags:
  - todo
id: 996319e6-2685-4284-a05d-6f4485a26d16
title: "Agent effort control"
status: open
opened: 2026-12-20
---

# Agent effort control

Effort is currently controlled by a hard `max_turns` cap. Definitions mark the caps temporary and point here.

Whether stronger machinery (token budgets, engine-injected soft thresholds, visible budgets) is needed is unproven: the original motivation was a single pre-cap reviewer run (2026-12-20, 17 turns, $0.51 at earlier pricing). `max_turns` counts `turn_end` rounds only, so per-turn token cost varies widely (roughly 5k-135k across recent subagent sessions); that variance is acceptable while the dollar bound stays small. There is deliberately no job deadline to reuse for wall-clock budgets (`delegate-client` polls with an infinite deadline; see architecture).

Revisit only on a trigger: a single delegated run whose cost is materially painful. Record the threshold when it happens. Until then, do not build budget machinery on assumptions.

---

Imported verbatim from `TODO.md` on 2026-12-31. Repo-relative links in the body refer to the agent-workspace repo, not this space.
