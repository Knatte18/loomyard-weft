---
round: 1
ledger:
    - key: cap-kill-in-tree-unreported-partial-report
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: scopeless-host-cap-per-process-only
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: docs-overclaim-scopeless-fallback
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: outer-process-death-orphans-measurement
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: check-by-hand-cannot-show-scope-total
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: spawn-allowlist-test-not-named-unrun
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: signal-exit-printed-as-minus-one
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised seven findings (review IDs F1 to F7, in the order of the ledger entries above).

- The main defect: a cap kill of a process the capped run started is not reported.
  A killed timing run yields partial timings, so the tracked report can lose sections while both processes exit 0.
- The second gating defect: ending the outer process alone leaves the capped measurement running, holding the lock and the gate slot.
- The scopeless-host cap limits each process alone. Whether that meets Goal item 2 awaits a ruling from `ly:orch`.
- The rest are wording in the docs and change description, and the signal exit message.
