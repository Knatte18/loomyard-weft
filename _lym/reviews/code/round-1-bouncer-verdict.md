---
verdict: CONTINUE
rationale: "Round 1 carries two gating design findings: F1 BLOCKING (a draining peer service still takes new runs from its own hubs, against D7) and F2 MEDIUM (a failed-release record outlives a farm that serves)"
---

F1 and F2 are both of class `design`, at BLOCKING and MEDIUM, so the decision rule gives `CONTINUE`.

F3 and F4 (MEDIUM) and F5 (LOW) are of class `consistency` and do not gate.
No finding was relabelled.
The review has no `## Focus departures` section, so there is none to ratify.

The review reports that F1 and F2 were traced through the code and not reproduced, and that the live release flow was read and not run.
