---
verdict: CONTINUE
rationale: "Round 1 carries three gating design findings at MEDIUM: F3 (a cancelled held fetch is misreported), F4 (the host probe skips the pass's carried gate) and F6 (no test pins the pass wiring)"
---

Round 1 has 11 findings: no BLOCKING, seven MEDIUM, three LOW and one NIT.
The decision rule gates on class `design` at MEDIUM or worse, and F3, F4 and F6 meet it.
F8 is also `design` but LOW, so it does not gate.

No finding is relabelled, and the review has no `## Focus departures` section.

F1 asks for something the fixer cannot do: only the run's parent can accept that the pass gate covers the catch-up and verdict fetches alone.
It is class `decision`, so it does not gate, but it stays open in the ledger until the parent rules or the diff covers the remaining calls.
