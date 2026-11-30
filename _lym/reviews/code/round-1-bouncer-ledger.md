---
round: 1
ledger:
  - key: newer-copy-handover-reads-build-before-pause-hold
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-test-class-restore-on-unrecorded-handover
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-test-unreadable-settle-records-newer-copy
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: docs-omit-unreadable-settle-records-handback
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: handoverto-doc-misstates-retrack
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: amendment-target-read-at-spawn-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-shedarbiter
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised LOW findings only.
They cover the newer-board-copy hand-over in `internal/sheddriver` (pause-hold order, two missing test rows, two doc comments),
a test assertion in `internal/shedarbiter` that no longer pins the read at the spawn,
and the change description's blast radius.
