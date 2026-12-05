---
verdict: CONTINUE
rationale: "Round 1 carries F1, a design-class MEDIUM finding (no shedengine test pins that halt_kind is persisted by a Halt Stuck and cleared by later writes), which is gating; F2 (LOW consistency) and F3 (NIT consistency) are non-gating. No relabels, no focus departures."
---

F1 is gating under the decision rule: class `design` at MEDIUM.
Its own entry shows no mislabel, so its class and severity stand.
F2 and F3 are `consistency` and do not gate.
The review has no `## Focus departures` section.
