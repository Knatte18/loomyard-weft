---
round: 1
ledger:
  - key: cut-skips-named-methods
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: no-per-test-setup-run-split
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: package-level-cut-not-shown
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: unsupported-slowest-test-bound-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: production-done-write-wiring-undriven
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised no gating finding.
The open items concern how the tier1 time cut was made and measured against the board entry, claims in the change description,
and the parent-push fixture no longer driving the production done-write wiring.
The two `decision` findings are the parent's to rule on.
