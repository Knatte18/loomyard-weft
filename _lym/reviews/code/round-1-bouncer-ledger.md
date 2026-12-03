---
round: 1
ledger:
  - key: summary-claim-other-combined-output-decoders
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding.
The change description says no other `internal/loomcli` test decodes an envelope from a real `lym` subprocess's combined output,
and the review reports two places in `smoke_prebootstrap_integration_test.go` that do.
The finding asks for a replacement bullet in the change description and no code change.
