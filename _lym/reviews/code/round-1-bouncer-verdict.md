---
verdict: CONTINUE
rationale: "F1 (BLOCKING, design, PATTERN-fabric-core) and F2 (MEDIUM, design: a stampless slug pruned before the floor reads as not ended) are gating; the review's focus departure on unread lock contexts is rejected and carried into round 2 focus"
---

Round 1 has two gating findings, so the loop has not converged.

- F1 is BLOCKING and design-class. It cites `PATTERN-fabric-core`, which `PATTERN.md` lists and which puts deciding rules in `fabriccore`, tested at tier0. It keeps its severity and class.
- F2 is MEDIUM and design-class: the review describes a behaviour change in which the bounded walk replays a commit the full walk set aside.
- F3, F5 (scope), F4 (decision) and F6 (consistency) are not gating by class. They stay open for the fix step. F4 asks for a choice from the parent, `ly:orch`.

No finding's class or severity is relabelled.

Focus departures: the one departure, that the lock contexts of `goneEntryEnded`, `landingRunDone` and `readOriginEnded` were not read, is **rejected**. The focus item asked which of those callers run under the board lock or the push lock or on the pull path, and the review settled that only for the weft pull (F3). The question goes into the round 2 focus.
