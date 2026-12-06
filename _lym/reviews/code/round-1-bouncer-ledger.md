---
round: 1
ledger:
    - key: parallel-test-redirects-process-logger
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: ended-runs-reconcile-drops-base-assertions
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: study-edits-name-another-task
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: refused-hold-write-origin-untouched-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: deferred-push-shell-branches-undriven
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: narrowed-assertions-without-loosened-check
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hold-setter-hook-taken-before-push
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first review; every finding is new.
The BLOCKING finding is a parallel test that redirects the process-wide logger.
Three MEDIUM `design` findings are test-coverage losses from folding tests onto shared hubs.
The scope finding is the study's outcome text naming another task's change.
The LOW and NIT findings are narrowed assertions and a hook taken too early.
