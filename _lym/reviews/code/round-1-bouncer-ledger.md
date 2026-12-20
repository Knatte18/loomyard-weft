---
round: 1
ledger:
  - key: crash-table-ignores-failed-row
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: wall-time-claim-lacks-before-figure
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (review verdict APPROVED) raised two LOW findings, neither gating.

- `crash-table-ignores-failed-row` (F1): the crash table in `internal/verifytree/verify_crash_integration_test.go` shares one fixture but its loop ignores `t.Run`'s result, unlike the pause table.
- `wall-time-claim-lacks-before-figure` (F2): `_lym/landing/summary.md` says the package's wall time barely moves and gives only the after figure.
