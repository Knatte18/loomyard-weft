---
round: 1
ledger:
  - key: seedrunfortest-doc-comment-stale-callers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: parity-scenario-comment-order-tally
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two comment defects in `internal/shedcli/parity_test.go`, both with the fix text given in the finding.
The doc comment on `seedRunForTest` still says every case driving a verb through `lym shed` calls it first.
The doc comment on `TestParity_Scenario` pins a count of ordering dependencies.
No design-class or BLOCKING finding was raised.
