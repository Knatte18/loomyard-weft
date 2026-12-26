---
verdict: CONTINUE
rationale: "Round 2's F1 is a design MEDIUM on disk-root-outlives-farm-role, a key already open in round 1 and still open: the ruled behaviour for a machine that drops its farm role is not built"
---

The latest round has no BLOCKING finding and two findings, F1 and F2.

F1 (carries F9) maps to `disk-root-outlives-farm-role`, which the facts list as open in round 1.
It is design-class at MEDIUM, so under the decision rule it gates.
The key was classed `decision` in round 1; the review now classes it `design`, because the arbiter's ruling asks for the behaviour to be built and none of it is.
F2 (carries F15) maps to `setup-scripts-not-updated`: decision-class LOW, held open for lack of an added entry in the decision record, and not gating.

No finding was departed from or relabeled. The review has no Focus departures section, and it cites no PATTERN entry.
