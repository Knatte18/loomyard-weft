---
round: 1
ledger:
    - key: batten-arbiter-strand-never-live
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: failed-arbiter-read-suppresses-stamped-halt-chase
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: batten-run-readers-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: chases-contract-lists-old-stalls
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: no-root-cause-trailer-or-no-bug-fixed
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: halt-chase-min-comment-misses-new-stalls
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unsettled-key-ignores-folded-repeats
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: added-dobby-behaviours-lack-failing-rows
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first review; every finding is open.
The gating set is F1 (BLOCKING, the prime's arbiter strand has no slug segment so the live-strand guard never matches for batten runs), F2 (a failed arbiter read suppresses the existing stamped-halt chase and post) and F3 (the batten-run production readers have no test).
F5 is a parent ruling, not a code change, so its fix changes a decision.
