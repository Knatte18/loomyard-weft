---
verdict: CONTINUE
rationale: "Round 1 carries five design findings at MEDIUM (F1, F2, F3, F4, F5): a failed own records delete skipping the own code delete, the remove envelope dropping the own-branch fields, and three untested loss guards; no BLOCKING, no relabels"
---

Round 1 is the first round, so there is no prior ledger and no key recurs.
The gating findings are F1 to F5, all class `design` at severity MEDIUM, which meets the `CONTINUE` condition.
F10 is class `design` at LOW and does not gate.
The other findings are of non-gating classes.

I relabelled no finding's class or severity.
No finding cites a PATTERN entry.
The review has no `## Focus departures` section, so there is no departure to ratify or reject.
