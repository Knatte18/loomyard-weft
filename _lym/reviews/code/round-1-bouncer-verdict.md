---
verdict: CONTINUE
rationale: "Round 1 carries two gating findings at MEDIUM, F1 and F2, both design defects in the fixer re-run rule at contracts/stencils/gatefix/gatefix-body-card.md line 28."
---

F1 says the prescribed re-run form can pass while running no test when the failed test is a subtest.
F2 says build, vet, package-level and lint failures are left with no sanctioned way to be re-checked.
Both are class `design` at MEDIUM, so the loop continues.

F3 and F6 are class `design` at LOW and do not gate.
F4, F5 and F7 are class `consistency`.
No finding was relabelled, no finding cites a PATTERN entry as violated, and the review has no `## Focus departures` section.
