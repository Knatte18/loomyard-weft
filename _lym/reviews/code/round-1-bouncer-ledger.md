---
round: 1
ledger:
    - key: in-process-loop-named-job-kills-driver-windows
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: checklist-and-hook-wait-not-folded-or-explained
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: package-level-regexp-load-left-outside-hubview
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: in-process-loop-goroutine-panic-unmarked
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: in-process-panic-recovery-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: start-heap-report-env-inherited-by-children
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: comments-still-describe-detached-loop-process
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-overstates-start-heap-report-coverage
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 reviewed the fold of the Go driver's keeper and loop into the driver's own process, the deferred load of hubview's parsed values and the start heap report.

The open findings centre on what changes when the loop runs inside the driver: the Windows named job, goroutine panics, the missing test of the recovery path and stale comments about a detached loop.
The rest concern scope left unexplained in the summary and the start heap report.
