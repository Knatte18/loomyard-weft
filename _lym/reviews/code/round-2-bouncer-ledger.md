---
round: 2
ledger:
    - key: farm-rerun-releases-lease
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: package-budget-unreachable
      rounds:
        - 1
      status: resolved
    - key: rerun-package-failure-reads-budget-only
      rounds:
        - 1
      status: resolved
    - key: voided-rerun-drops-stray-file
      rounds:
        - 1
      status: resolved
    - key: failedtests-refuses-budget-line
      rounds:
        - 1
      status: resolved
    - key: launches-leak-untested
      rounds:
        - 1
      status: resolved
    - key: mixed-result-stand-line-untested
      rounds:
        - 1
      status: resolved
    - key: cached-replay-adds-test-times
      rounds:
        - 1
      status: resolved
    - key: deleted-package-marks-parent-touched
      rounds:
        - 1
      status: resolved
    - key: farm-budget-rerun-untested
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: budget-keys-guard-unpinned
      rounds:
        - 1
      status: resolved
    - key: integration-test-asserts-stderr-wording
      rounds:
        - 1
      status: resolved
    - key: budgetwayforward-exported
      rounds:
        - 1
      status: resolved
---
Round 1 raised 13 findings; round 2's prior answers resolve all but two.
The farm-lease question was ruled option (a) by the parent, and round 2 carries it as F14: the farm route's budget re-run must take slots through `acquireSlot`, with a `Pattern-Departure:` trailer.
F15, the farm-route budget re-run test, is in scope under that ruling and stays open.
