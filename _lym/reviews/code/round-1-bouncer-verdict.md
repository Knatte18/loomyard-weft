---
verdict: CONTINUE
rationale: "F1 is BLOCKING: the new test TestRun_FreshStartRespawnsTheChildOfACutRun adds stand-ins that the listed entry PATTERN-test-stand-ins forbids for a new change, with no Pattern-Departure trailer or ruling reported, and the choice between a ruling and a rebuild is the parent's"
---

Round 1 has four findings: F1 (BLOCKING, decision), F2 (LOW, design), F3 (LOW, consistency) and F4 (NIT, consistency).
F1 alone keeps the loop open.
F2 is the only design-class finding, and it is LOW, so it would not do so by itself.
No finding is relabelled, and there is no previous ledger.
The review carries no `## Focus departures` section, so there is nothing to ratify.

F1 cites `PATTERN-test-stand-ins`, which `PATTERN.md` lists, so it stays BLOCKING in its own class.
The entry's background file says "No change adds a stand-in this rule forbids."

F1 needs a call from the parent, `ly:orch`, between these:

- (a) accept the stand-ins for this cross-module pin, recorded as a ruling on this run;
- (b) rebuild the test with fewer stand-ins, which by the review's own account narrows the departure and does not remove it.
