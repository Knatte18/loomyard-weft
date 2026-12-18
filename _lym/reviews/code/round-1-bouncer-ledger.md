---
round: 1
ledger:
  - key: battencli-nil-seam-table-misses-parked
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: parked-notice-names-released-or-done-task
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, neither gating.

- `battencli-nil-seam-table-misses-parked` (F1): the new `RaddleFile.Parked` seam has no `intentionallyNil` entry in batten's seam test. The review gives the entry to add.
- `parked-notice-names-released-or-done-task` (F2): the live `Parked` closure tests the park alone, not whether the task is still an unreleased draft. The review gives the condition to add.
