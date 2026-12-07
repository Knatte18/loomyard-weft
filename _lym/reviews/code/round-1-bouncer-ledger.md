---
round: 1
ledger:
  - key: alphabet-test-passes-partial-entry
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-card-scope-seeding
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: rejected-handle-finding-prints-alphabet-id
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 approved the diff with three findings, none gating.
The alphabet coverage test accepts an entry with nil function fields.
The change description's blast radius leaves out the card-scope seeding change in `planparser`.
The rejected-handle finding prints the alphabet id where a display name belongs.
