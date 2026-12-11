---
round: 1
ledger:
    - key: farm-rig-finalize-only-tests-uncovered
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: failed-adopt-render-drops-upkeep-call
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: droppable-notice-wording-finalize-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gate-key-table-omits-board-tidy-adopt
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: upkeep-fragment-assumes-two-calls
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: no-upkeep-fragment-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-narrower-than-diff
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1: seven findings. F1 (BLOCKING design) says the farm-rig tests marked for finalize only run neither at narrowed landing nor in the scheduled adopt call; the fix adds an upkeep marker and rewrites the claims. F2 to F7 are LOW and mostly wording or doc consistency.
