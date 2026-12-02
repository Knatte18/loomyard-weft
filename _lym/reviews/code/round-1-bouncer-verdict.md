---
verdict: CONTINUE
rationale: "Round 1 carries two design-class MEDIUM findings, F1 (server-kill row lists before the killed server is gone) and F2 (fixed set path of the episode option has no regression test), so the decision rule says CONTINUE; no finding was relabelled."
---

Round 1 has 9 findings: 0 BLOCKING, 2 MEDIUM, 7 LOW.
F1 and F2 are class `design` at MEDIUM, which gates.
F3 to F7 are `design` at LOW and F8 and F9 are `consistency` at LOW; none gates alone.
No finding was relabelled, and the review carries no `## Focus departures` section.
No ledger key recurs, and no key was open in an earlier round.
