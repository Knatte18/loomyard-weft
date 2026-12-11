---
round: 1
ledger:
  - key: routed-prefix-comment-field-position
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-fixture-folds-reroute-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW consistency findings and no gating one, and the loop converged.
`routed-prefix-comment-field-position` (F1) is a stale comment in `internal/haltnote/haltnote.go`.
`test-fixture-folds-reroute-row` (F2) is a fixture in `internal/haltnote/haltnote_test.go` that describes a row the shed does not write.
The review states the exact text change for each.
