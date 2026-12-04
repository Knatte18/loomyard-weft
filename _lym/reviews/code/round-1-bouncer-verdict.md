---
verdict: CONTINUE
rationale: "Round 1 carries a gating finding, F1 (design, MEDIUM: no test catches a lost build before the local rerun of a shared_build tier in rerunAfterFarm); no BLOCKING findings, no relabels, no focus departures."
---

The decision rule gives `CONTINUE` on F1, a `design` finding at MEDIUM.
F2 (consistency, MEDIUM) and F3 (decision, MEDIUM) are non-gating by class.
The remaining findings are LOW or NIT.
No finding's class or severity is relabelled.
F3 turns on whether a build per farm run meets the board entry's "build once on the farm host", which the review leaves to the run's parent.
