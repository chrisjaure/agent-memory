# Review Triage PR 70 Walkthrough

Human walkthrough page for [PR #70: feat(skill): adaptive PR review triage as a self-contained subsystem](https://github.com/chrisjaure/agent-workspace/pull/70) (open, CI check green, awaiting maintainer review). Working task: [[Projects/agent-workspace/Todos/adaptive-pr-review-triage]]. Decision record in the PR: [ADR-0025](https://github.com/chrisjaure/agent-workspace/blob/feat/review-triage-skill/docs/adr/0025-adaptive-pr-review-triage-calibration-gate.md).

## TL;DR

- This PR resurrects the closed PR #43 experiment as a usable subsystem: a user-invoked skill that decides *how much* review a change warrants before anyone reviews it.
- Most of the diff (+1,772 lines, 16 files) is salvaged, tested code moved almost unchanged into one self-contained skill directory. The new writing is the procedure (SKILL.md) and the decision record (ADR-0025).
- Nothing about accuracy is proven yet, by design: the skill only runs when explicitly invoked until a separate calibration study passes. The PR proves the machinery works, not that its tiers are right.

## The mental model (one minute)

```
target (PR / branch / commit / worktree)
  -> pin merge-base, list commits
  -> GATES: red gate or exposed secret?  yes -> BLOCK, stop
  -> SENSOR (deterministic code): facts + a floor tier it may not go below
  -> MODEL (reads a packed, budgeted diff): a proposed tier + confidence
  -> MERGE (code, not prose): final tier = max(floor, model), fail-closed
  -> LANES dispatched in parallel, each with focus questions:
       reviewer  (tier1+)   architect (hinted)   comment (hinted)
```

Two ideas carry the design:

1. **The floor is code, the suggestion is a model.** The sensor reads the diff mechanically (sensitive paths, breaking markers, comment lines) and sets a minimum tier. The model can raise the tier, never lower it. Low confidence means: floor lanes only, and a human is asked before any raise.
2. **Tier0 does not mean "no review at all."** A comment-only or governing-docs change skips the *reviewer* but still dispatches the hinted comment/architect lane. (This was a deliberate change from the experiment, whose hints were dead at tier0; flagged for your confirmation below.)

## Walk the commits (the story in order)

| # | Commit | What it is | Why it comes first |
|---|---|---|---|
| 1 | `2e6d8ee` docs(adr): draft ADR-0025 | The 27-line decision record: placement, invocation mode, calibration gate | Read this first; everything else is implementation of it |
| 2 | `6320b4b` feat(skill): salvage review triage core | The experiment's sensor/merge/pack/records scripts + 30 tests, moved into `pi/skills/review-triage/` | Proves the old code was sound before building a caller on it |
| 3 | `d37fa6b` fix(skill): fail loud, tier0 lanes | Hardening after an independent advisor review of commit 2 | Small, surgical; the findings are listed below |
| 4 | `960d1d2` feat(skill): dispatch skill | SKILL.md: the procedure a root agent follows to run all of it | The actual new product surface |
| 5 | `756ab3f` merge main into branch | Housekeeping merge after `main` moved | Nothing semantic; CI re-ran green after it |
| 6 | `1e838f5` feat(skill): pin classifier call | Decision model made concrete: codemode classify snippet in SKILL.md step 4, agent reasoning over the pack forbidden | Added on maintainer review direction (classifier chosen because its tokens cost far less than agent tokens) |
| 7 | `3249491` feat(skill): direct script calls | Snippet runs sensor+packer via `tools.bash` inside codemode; temp files and `cat` gone | Maintainer review simplification; packed diff still never leaves the sandbox |
| 8 | `71e2e5d` test(skill): drop tautological contract test | Removes `skill-contract.test.ts` (4 tests asserting SKILL.md contains strings written with it) | Maintainer review: passed by construction, could not catch behavior drift |

## File map, grouped by job

| Group | Files | Lines | What to know |
|---|---|---|---|
| Decision | `docs/adr/0025-...` | 27 | The contract. Date/PR stamp finalized at merge (normal ADR flow) |
| Procedure | `pi/skills/review-triage/SKILL.md` | 105 | Everything the invoking agent does, step by step |
| Engine: sensor | `scripts/review-signals.ts` | 561 | Diff in, facts + `hardTierFloor` + lane hints out. Never a final tier |
| Engine: merge | `scripts/review-merge.ts` | 225 | The fail-closed `max(floor, model)` rule as a CLI over JSON |
| Engine: pack | `scripts/review-pack.ts` | 86 | Shrinks a diff to a token budget for the model, naming omissions |
| Engine: plumbing | `scripts/review-records.ts` | 264 | Shared git plumbing under sensor and packer; least interesting, skim last |
| Tests | `tests/review-{signals,merge,pack,records}.test.ts` | 460 | 30 salvaged tests, green unchanged except relocation fixes |
| Wiring | `tsconfig.json`, `tests/tsconfig.json`, `mise.toml`, `scripts/affected.ts`, `tests/extension-check.sh`, `tests/affected.test.ts` | ~50 | Makes skill-local code visible to typecheck, lint, and incremental test selection |

## Decisions you are actually approving

1. **Self-contained skill over canonical `scripts/`** (your call: colocation and cohesion, not portability). Consequence handled in-diff: colocated tests get discovered by `scripts/affected.ts` (`pi/skills/*/tests/*.test.ts`), and non-TypeScript skill inputs like SKILL.md escalate test selection to FULL so skill edits cannot silently escape checks.
2. **User-invoked only for now** (`disable-model-invocation: true`). Ambient triggering on an uncalibrated classifier would spend real subagent dispatch on noise. The flip condition is written into ADR-0025.
3. **Calibration is a later slice, not this PR.** The gate (blind independent labels, temporal tuning/validation split, floor-only and size-only baselines, per-tier false-low rates) is specified in the ADR but not run here.
4. **Gates before model.** The skill inventories automated gates and secret-scans added lines *before* any packed diff reaches a model; a red gate or exposed secret BLOCKs dispatch. Missing gates do not block; they are recorded as unverified coverage.
5. **Merge-base pinning.** The caller computes the merge-base explicitly, so a branch behind its base never diffs endpoint-to-endpoint (reverse-noise bug class in the experiment's CLI range mode).
6. **Human force-tier beats everything**, and is sourced only from the invocation text.
7. **The decision model is the classifier, never the agent** (commit 6). The codemode snippet reads the pack inside the sandbox and returns only the verdict JSON, so the packed diff never enters the deciding agent's context. Classifier failure merges floor-only and records the model as unavailable. (A prose-matching contract test briefly guarded this and was removed on maintainer review as tautological: commit `71e2e5d`.)

## What the advisor review changed (commit 3)

An independent second opinion on the salvage found three real defects, all fixed before the skill was built on top:

- The merge CLI coerced a missing/invalid floor to `tier0_trivial` and silently dropped an invalid model tier. Now it throws.
- `confidence: NaN` slipped past the low-confidence check (`NaN < 0.6` is false). Now non-finite or out-of-range confidence takes the low-confidence branch.
- Hinted lanes were gated off at tier0, making the sensor's own hints dead exactly where triggered. Now hints dispatch at tier0 (decision 2 in the mental model).

Its remaining items (large-diff buffer limits, pack budget edge cases) were judged checkpoint-3 caller concerns, not salvage defects, and are not in this PR.

## What was deliberately not salvaged from PR #43

- The end-to-end codemode caller and the user-invoked meta-skill prototype (replaced by SKILL.md).
- Research/corpus notes and the records CLI surface beyond the shared plumbing substrate.
- Historical signals (author ownership, per-file defect history): designed follow-up, out of scope here.

## Evidence, and its honest limits

| Claim | Evidence | Limit |
|---|---|---|
| Checks pass | `mise run check` green locally; CI `check` SUCCESS on the PR | CI used `check:full`; local runs are affected-incremental |
| Salvaged code still works | 30/30 tests pass; diff against experiment is relocation-only (comments + repo-root path) | Tests prove behavior, not tier accuracy |
| Skill procedure works end to end | Two fresh-session smokes: (1) prose-only commit triaged to tier0 skip, no dispatch; (2) same commit with `force tier1_standard` dispatched reviewer with attached diff + focus list and returned a verdict. Plus the step-4 snippet run verbatim: jev-1.16 returned tier1 at 0.61 confidence, both lanes true, merge source `model` | **Smoke, not calibration.** Note: smoke (1) used an agent-reasoning fallback that maintainer review has since forbidden; the pinned snippet supersedes it. No accuracy claim is made anywhere in the PR |
| Skill is well-formed | `check_skill.py`: PASS (413-char description, 100-line body) | WARN: individual test files are not named in SKILL.md (the `tests/` directory is) |

## Suggested 15-minute review path

1. ADR-0025 (27 lines): do you agree with the placement, invocation, and gate?
2. `SKILL.md` (105 lines): follow it as if you were the invoking agent. Anything you would refuse to do?
3. `review-merge.ts`: read the merge function and the new tests (NaN, tier0 lanes, fail-loud CLI). This is the safety core.
4. Skim `review-signals.ts` taxonomy section only: are the sensitivity tags and tier floors the ones you want for this repo?
5. `scripts/affected.ts` diff: convince yourself colocated tests cannot be silently skipped.
6. Skip for now: `review-records.ts` plumbing and the corpus-derived signal fixtures.

## Open questions for you

- **Confirm the tier0 semantics change** (hinted lanes dispatch, reviewer skipped). It departs from the experiment; the alternative is tier0 = nothing dispatches and hints are informational only.
- **ADR stamp at merge:** approve ADR-0025 text as-is, or edit before merge? The PR header carries a draft note to be finalized by the normal merge flow.
- **Calibration slice sizing:** after this merges, how large a labelled corpus do you want before the flip to model-invoked? That sizes the follow-up task on [[Projects/agent-workspace/Todos/adaptive-pr-review-triage]].

## Glossary

- **Tier**: review depth. `tier0_trivial` < `tier1_standard` < `tier2_high_risk`.
- **Floor**: the minimum tier set deterministically by the sensor. The model may raise, never lower.
- **Lane**: one specialist review pass (reviewer / architect / comment), dispatched as a subagent.
- **Lane hint**: sensor evidence that a lane is warranted (e.g. governing-docs change hints architect).
- **Force-tier**: a human-supplied tier in the invocation text; beats floor and model, lanes recomputed from it.
- **Pack**: a token-budgeted rendering of the diff for the model, with omissions named rather than silently dropped.
