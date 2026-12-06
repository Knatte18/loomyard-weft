---
verdict: CONTINUE
rationale: "Round 2 carries BLOCKING F1 (final tier1 rows measured on the farm without -count=1 -v, contradicting the summary), so the loop has not converged; no finding was relabeled."
---

Round 2's F1 is BLOCKING and class `scope`: the two `tier1 | final` rows in the summary's Measurements come from farm runs, while the base rows are local `-count=1 -v` runs.
The decision rule continues on any BLOCKING finding, whatever its class.

F2 is the carried tier0 finding, MEDIUM, class `scope`, on key `tier0-move-waived-unrecorded`.
It is not gating, since only `design` is gating, and it waits on the parent's waiver or a build.

The review's `## Focus departures` section departs from the focus note on the tier0 waiver.
The departure is ratified: the review carries the finding at its prior severity because the parent ruled it in scope, and its class `scope` matches that ruling.

No finding's class or severity was relabeled.
