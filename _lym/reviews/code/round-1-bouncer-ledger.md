---
round: 1
ledger:
  - key: farm-cut-drops-three-only-checks
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
---

Round 1: one finding (F1, `decision`, MEDIUM) and no production defect reported.
The `lymnet/farmserve` test cut removes the only checks found for the runner init reaping an orphan, the refusal with no go program on PATH, and a start refused while the server drains.
The choice between accepting these gaps and restoring the checks is deferred to the run's parent.
It rests on D4 against the record's Goal.

Left unchecked by the review: the test rows, flows and rigs of `internal/driftengine`, `internal/orchengine`, `internal/orchcli` and `internal/beamcli`; the `orchcli`, `orch-cut`, drift and `beam-cut` Loosened-Check holders; D5's deletion list and D7's figures, since `_lym/landing/summary.md` did not yet exist.
