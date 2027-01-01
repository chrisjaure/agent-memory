---
tags:
  - todo
title: "Graduate recording protocol to repo record"
parent: "[[Todos/memory-rigor]]"
status: open
opened: 2027-01-01
description: Move the adopted provisional recording protocol from its task page into a canonical repo record with a Protocol pointer, re-running the ADR test at graduation.
---

# Graduate recording protocol to repo record

**Problem:** [[Todos/define-recording-protocol-for-memory-pages]] is adopted provisional and governs recording in principle, but nothing mechanically consumes it: [[Protocol]] does not mention it, no query or lint reads its section marking, and a fresh session following Protocol and the Board would never encounter it. Adoption without a discovery path produces no observed usage to adapt from.

**Evidence**

- Space search for "recording protocol" (2027-01-01, this session): inbound references only from [[Todos/memory-rigor]] and [[Todos/research-upstream-prior-art-for-rigor]]; [[Protocol]] contains no reference.
- [[Todos/define-recording-protocol-for-memory-pages]] section 7 adaptation clause: slice stays open as the protocol's home while provisional and closes only when the text graduates (repo record canonical, pointer from [[Protocol]]).
- [[Todos/finalize-coordination-protocol]] owns Protocol finalization and the general durable-decisions graduation destination; it does not carry this protocol's text or this move.

**Open questions**

- Destination: which living repo guide hosts the operational text, and does graduation now include an ADR (repo test re-run against current text per section 6/7 of the protocol page), or guide-only with the ADR deferred until observed usage exists?
- Timing tension to resolve explicitly: section 7 review trigger (a) (first decision slices recorded under the protocol) has not happened yet. Graduating to a living guide does not freeze the text (guides stay revisable, as does the amendment log), but an ADR does record a settled decision; maintainer to pick.
- Mechanics: pointer wording in [[Protocol]], amendment-log migration (log becomes the guide's change record or stays on the closed slice page), and the recording slice's Resolution section at close.

**Status: maintainer directed graduation as the next step (2027-01-01); destination and ADR timing above are open for maintainer decision before execution.**
