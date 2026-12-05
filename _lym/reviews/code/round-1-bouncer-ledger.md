---
round: 1
ledger:
  - key: clear-project-run-status-test-only
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: loom-split-keys-no-retired-entries
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: arras-profiles-reconcile-no-load-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: raddle-entry-task-leftover
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: cleanup-doc-filing-mark-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: raddlefile-test-duplicate-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: childrecipe-test-redundant-arras-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings.
F1 (`clear-project-run-status-test-only`) is BLOCKING: the method lost its production caller.
F2 and F3 are MEDIUM `design`: missing `RetiredKeys` for the dropped `loom.split.*` keys, and no end-to-end test of the arras drop through the profiles reconcile.
F4 is a MEDIUM blast-radius mislabel in the change description.
F5 to F8 are LOW cleanups.
