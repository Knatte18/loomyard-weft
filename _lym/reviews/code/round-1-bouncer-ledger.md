---
round: 1
ledger:
  - key: latest-twenty-row-cannot-fail
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: wait-loop-move-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: queue-ticket-probe-race
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: holder-gate-key-roundtrip-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: waiter-description-removal-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: non-tier-holder-multislot-rows-missing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: waiters-order-unpinned
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings, none carried from an earlier round.
Two gate: the chooser's latest-20 row passes with the cap broken, and no test drives the wait loop's move through held slots.
The ticket-creation race is the one finding whose fix changes an approach (locking a `.new` name, then renaming).
The rest are test gaps and the merge-danger door label.
