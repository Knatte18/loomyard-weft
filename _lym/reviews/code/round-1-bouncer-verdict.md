---
verdict: CONTINUE
rationale: "Round 1 carries a BLOCKING design finding (F1, an unreported cap kill that can splice a truncated report with exit 0) and a MEDIUM design finding (F4, outer process death orphans the measurement); no finding relabeled, no focus departures"
---

The decision rule gives `CONTINUE`: the latest round carries F1 (BLOCKING, design) and F4 (MEDIUM, design).

The other findings (F2 decision, F3 consistency, F5 and F6 consistency LOW, F7 design LOW) do not gate by themselves.
They stay open in the ledger.

F2 asks the run's parent (`ly:orch`) for a ruling: whether a per-process data-segment limit is enough for Goal item 2's cap on a scopeless host, or a tree-wide cap must be built.
This judge does not decide that choice.

No finding was relabeled.
The review has no `## Focus departures` section.
No finding cites a `PATTERN.md` or `PATTERN.local.md` entry.
