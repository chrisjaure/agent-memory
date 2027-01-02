---
tags:
  - todo
status: in-progress
opened: 2026-12-25
---

# Adaptive PR review triage as a real subsystem

Build adaptive PR review triage properly, relatively soon. Motivation: route each PR to proportional review effort (deterministic floor plus a decision model reading the packed diff, merged fail-closed) instead of one review depth for everything.

PR #43 ("experiment: adaptive PR review triage", branch `feat/review-signal-extractor` at `f9d0521`) was closed unmerged on 2026-12-25: it added 1,854 lines across 15 files to canonical `scripts/` with no production caller, which is too much permanent noise for a six-commit smoke experiment. The branch and PR remain the reference implementation and validation record; do not merge it as-is.

When picked up, build it as a subsystem, not a script pile: (1) a root-invoked skill that actually runs triage and dispatches reviewer/architect lanes from the verdict, so the code has a caller; (2) an ADR recording the placement and ownership decision; (3) a calibration gate before routine use (blind independent labels, temporal tuning/validation split, floor-only and size-only baselines, per-tier false-low rates), since the experiment's expected tiers were assigned by the experimenter. Historical signals (author ownership, per-file defect/hotspot history) are the designed follow-up for reviewer routing; they are not implemented.

## Decision (maintainer-approved 2027-01-02)

- Invocation: user-invoked only until the calibration gate passes, then model-invocable.
- Placement: self-contained skill (code, taxonomy, tests, procedure colocated) for cohesion, not portability; ADR records the decision.
- Scope this slice: ADR + salvaged core (signals + merge) in the skill + dispatch skill; calibration study is a later slice, with the gate recorded in the ADR as the flip condition for model-invocable/routine use.
- Signal additions from sources review: automated-gates inventory, BLOCK depth for red gates/exposed secrets, per-reviewer focus lists, reversibility dimension.
- Subsystem slice landed as PR #70 (ADR-0025 draft in-branch, stamp at merge). Calibration study remains a later slice and gates model-invoked use.

---

Imported verbatim from `TODO.md` on 2026-12-31. Repo-relative links in the body refer to the agent-workspace repo, not this space.

