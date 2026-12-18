---
verdict: CONTINUE
rationale: "F1 is a design-class MEDIUM finding (gating) - missingCapabilitySkip covers only the three reasons seen in one peer call, leaving other host-capability skips unrun; no relabels, no focus departures in the review."
---

Round 1 carries one gating finding: F1 (design, MEDIUM, `internal/gatecli/counters.go:102`). Under the decision rule that means CONTINUE.

The other findings are not gating. F2 is consistency MEDIUM, F3 is decision MEDIUM and F4 is design LOW. None of them was relabelled. The review has no `## Focus departures` section. The Rejected item (green carry on hosts lacking these capabilities) is consistent with existing Landlock and user-bus behaviour and I leave it rejected.
