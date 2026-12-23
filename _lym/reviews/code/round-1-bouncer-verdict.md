---
verdict: CONTINUE
rationale: "Round 1 carries two gating design findings at MEDIUM, F1 (a failing fixer change over a moved parent leaves the fix caps) and F2 (a fix review and new fixer can run before the moved parent is merged); no finding was relabelled."
---

F1 and F2 are both class `design` at MEDIUM, so the decision rule gives `CONTINUE`.
Both sit on the `fixerEndParentMoved` path of `runFixer` in `internal/landingshed/finalize.go`, and F2's fix depends on the one F1 describes.
F3 and F4 are `design` at LOW and do not gate.
The other findings are `decision` or `consistency`, at LOW or NIT.
No finding was departed from, and the review carries no `## Focus departures` section.
F5 leaves a choice to the run's parent: accept that a failed landing-queue read ends the call, or have the run wait and read the queue again.
