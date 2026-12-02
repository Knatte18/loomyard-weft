---
round: 1
ledger:
  - key: pinned-farm-move-line-reason
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gateslot-doc-omits-pin
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1 (`pinned-farm-move-line-reason`): `moveLine` in `internal/gatecli/farmchoice.go` gives an expected-finish gain as the reason for a pinned move back to the farm.
F2 (`gateslot-doc-omits-pin`): the `# Machine choice` section of `internal/gateslot/doc.go` does not mention the pin.
Neither is gating at its severity.
