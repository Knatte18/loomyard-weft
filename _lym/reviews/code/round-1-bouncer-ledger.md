---
round: 1
ledger:
  - key: start-order-adopt-hold-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overview-queue-cell-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: bug-fix-root-cause-trailer-missing
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1 opened three MEDIUM findings.
The start order's new adopt-hold handling in `internal/boardengine/render.go` has no test.
`docs/overview.md` still says the Queue cell names what holds a task.
No commit of the range carries the `Root-Cause:` trailer the bug entry requires.
