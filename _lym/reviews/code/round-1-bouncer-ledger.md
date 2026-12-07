---
round: 1
ledger:
  - key: gate-wait-keyed-to-run-starter
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gate-fixer-waits-not-excluded
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: front-strand-write-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gatewaits-field-uncommented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-wait-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, none BLOCKING.
The central one is that a session's gate wait was attributed to the strand that started a detached run,
so joining callers and `--wait` calls were not excluded from the run limit.
The cold gate fixer's runner was also left unwired.
The rest concern test coverage of the strand write and the runner wiring, a missing field comment, and the change description's merge-danger door.
