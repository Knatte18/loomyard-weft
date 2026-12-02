---
verdict: CONTINUE
rationale: "Round 2 carries one BLOCKING finding, F12 (register cannot link a shared file on native Windows), so the decision rule gives CONTINUE; F1 to F11 are resolved and no label was changed."
---

F12 is class `decision` and BLOCKING, and a BLOCKING finding is never relabelled downward.
It is first raised in round 2, so it blocks on severity alone.
The review reports F1 to F11 as resolved, and none of them recurs in round 2.
The review has no `## Focus departures` section, so nothing is ratified or rejected.
