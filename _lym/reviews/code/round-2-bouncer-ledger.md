---
round: 2
ledger:
  - key: clear-project-run-status-test-only
    rounds: [1]
    status: resolved
  - key: loom-split-keys-no-retired-entries
    rounds: [1]
    status: resolved
  - key: arras-profiles-reconcile-no-load-test
    rounds: [1]
    status: resolved
  - key: blast-radius-understated
    rounds: [1]
    status: resolved
  - key: raddle-entry-task-leftover
    rounds: [1]
    status: resolved
  - key: cleanup-doc-filing-mark-stale
    rounds: [1]
    status: resolved
  - key: raddlefile-test-duplicate-row
    rounds: [1]
    status: resolved
  - key: childrecipe-test-redundant-arras-row
    rounds: [1]
    status: resolved
---

Round 1 raised eight findings; round 2 resolved all of them and raised none.
The BLOCKING dead-method finding, the two MEDIUM `design` findings on retired keys and the arras reconcile test, the blast-radius mislabel and the four LOW cleanups are closed.
