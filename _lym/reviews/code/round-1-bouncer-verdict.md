---
verdict: CONTINUE
rationale: "Round 1 carries a gating finding, F1 (design, MEDIUM): a driver restarted while a second arbiter attempt runs at a stop key reads it as closed and can answer the next halt with that attempt's verdict on the earlier one."
---

The decision rule says `CONTINUE` while the latest round carries a design finding at MEDIUM or worse.
F1 is one.
No finding is BLOCKING, and no finding's class or severity is relabelled.

F2 (scope, MEDIUM) is not gating by its class, and its own entry shows no mislabel: it names a path the change did not cover.
It stays open in the ledger.

The review carries no `## Focus departures` section, and there is no earlier ledger.
No finding cites a `PATTERN.md` entry.
