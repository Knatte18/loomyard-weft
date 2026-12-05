---
verdict: CONTINUE
rationale: "Round 1 carries two gating-class (design) MEDIUM findings, F1 and F2, both in awaitParentBeforeLaunch in internal/kwinplace/arm.go; F3 is scope-class and non-gating. No relabels."
---

F1 (the pre-launch parent wait ignores the arm verb's remaining budget) and F2 (a wait that gives up plans from the pre-wait snapshot) are `design` at MEDIUM, so the decision rule gives `CONTINUE`.
F3 (no log line for an arm script that loads but misses its window) is `scope` class, so it is not gating, but it is still open for the fixer.
No finding is BLOCKING, and no finding was relabeled.
This is round 1, so there is no earlier ledger and no focus departures section to ratify or reject.
