---
round: 1
ledger:
    - key: intake-tests-stand-in-for-modules
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: duplicate-bug-label-constant
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: last-tick-end-set-mid-tick
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: backticked-outcome-words-unread
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: chain-below-hold-at-every-level
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: gap-rule-not-isolated-by-test
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: failed-post-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: narrow-readintakeoutcomes-test
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: transient-chain-read-holds-note
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: label-words-matched-as-slugs
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-intakestart-header
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: misnamed-intakestep-failure-step
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised twelve findings, F1 to F12, in the order of the ledger keys above.
No earlier ledger exists, so nothing recurs.
F1 needs a parent choice between accepting the seam stand-ins and building the missing recordings.
F3 changes where the tick end is recorded, so its fix needs a fresh review.
The rest are local corrections.
