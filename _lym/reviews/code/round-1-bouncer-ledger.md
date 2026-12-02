---
round: 1
ledger:
    - key: farm-rerun-releases-lease
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: package-budget-unreachable
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: rerun-package-failure-reads-budget-only
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: voided-rerun-drops-stray-file
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: failedtests-refuses-budget-line
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: launches-leak-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: mixed-result-stand-line-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cached-replay-adds-test-times
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: deleted-package-marks-parent-touched
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-budget-rerun-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: budget-keys-guard-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: integration-test-asserts-stderr-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: budgetwayforward-exported
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first review; it raised 13 findings, mapped one key each in the order F1 to F13.
The farm-lease question (F1) needs the parent's ruling.
F2 and F3 to F7 gate the next round; the rest are local corrections.
