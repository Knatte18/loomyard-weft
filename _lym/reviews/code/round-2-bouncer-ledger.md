---
round: 2
ledger:
    - key: grant-beats-move-keeps-farm-weighing
      rounds:
        - 1
      status: resolved
    - key: choice-record-lacks-deciding-inputs
      rounds:
        - 1
      status: resolved
    - key: placement-trace-and-record-unpinned
      rounds:
        - 1
      status: resolved
    - key: farm-rerun-record-says-farm
      rounds:
        - 1
      status: resolved
    - key: farm-down-mid-wait-erases-weighing
      rounds:
        - 1
      status: resolved
    - key: unread-local-pool-zero-weighing
      rounds:
        - 1
      status: resolved
    - key: choose-machine-assertion-tautological
      rounds:
        - 1
      status: resolved
    - key: local-pick-test-wall-clock
      rounds:
        - 1
      status: resolved
    - key: barred-auto-test-row-redundant
      rounds:
        - 1
      status: resolved
    - key: unrelated-tier-timeout-change
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: gatecli-doc-past-ratchet-entry
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: gateslot-runlog-past-ratchet-entry
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened the placement-record cluster and some test-quality findings; round 2 resolved all nine of those keys.
The tier-timeout key stays open: the test change is ruled in scope, but the change description still does not name it.
Round 2 added two file-length findings: the round-1 fixes grew `doc.go` and `runlog.go` past their ratchet entries, and the guard test runs only at parent-align and finalize.
