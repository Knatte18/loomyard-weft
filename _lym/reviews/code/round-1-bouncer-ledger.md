---
round: 1
ledger:
  - key: record-interrupted-stop-swallows-lookup-errors
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: record-stop-wiring-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: interrupted-stop-test-duplicates-sweep-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three LOW findings and nothing worse.
They cover `RecordInterruptedStop` returning nil on every run lookup error,
no gated test pinning the `recordStop` wiring in orchcli,
and a sweep assertion in the new stop test that an existing sweep table row already holds.
