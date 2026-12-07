---
round: 1
ledger:
  - key: tier0-move-and-rig-sharing-not-made
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: gated-tier1-cut-claim-unpaired-runs
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: bound-not-raised-claim-understates-concurrency
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: light-weighted-tests-compile-farm-server
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: comments-say-one-unit-hold-takes-two
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: startgate-ignores-light-weight-for-stand-ins
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: ordered-unit-handout-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: study-outcome-names-task-slug
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-file-header-split-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: after-measurement-not-on-head
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 opened every key.
The one that holds the loop open is the missing structural work: no decision moved from a live rig into tier0 rows,
no rig or built binary is newly shared, and the change description gave no reason for leaving that out.
The rest concern claims in the change description, the tree weights in the `gatecli` tests and their comments,
an untested ordered hand-out and the study's outcome text.
