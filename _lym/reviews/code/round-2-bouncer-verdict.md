---
verdict: CONTINUE
rationale: "Round 2 carries BLOCKING finding F2 (class-parametrized-no-tier0-reader-test, new key, design): no tier0 test reads class-parametrized.xml, so the round continues; F1 carries the parent-held decision finding and the other round 1 keys are resolved."
---

The latest round carries one BLOCKING finding, F2, so the decision rule gives `CONTINUE`.
F2 is on a key first raised in round 2, but a BLOCKING finding blocks convergence on any key.
No relabels.
Round 2's F1 carries round 1's F2 (`farm-roundtrip-test-never-passed`), a `decision` finding deferred to the run's parent; it is not gating-class.
Round 1's F1, F3 and F4 are resolved per the review's prior answers.
The review has no `## Focus departures` to ratify; it reports none.
