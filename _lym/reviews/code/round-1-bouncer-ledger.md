---
round: 1
ledger:
  - key: detached-capture-child-after-merge-untested
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: unknown-phase-refusal-unreached-by-test
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: respawn-progress-write-absorbed-before-sample
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: plan-ahead-mark-not-cleared-without-record
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: ahead-check-arm-of-goto-guard-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: damaged-merge-record-blocks-branch-point
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lost-merge-record-stalls-resume
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-parent-skips-clean-tree-check
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dobby-notice-ignores-progress-record
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: respawn-comments-name-status-file-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: guard-admission-after-merge-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refusal-rows-miss-mixed-set-and-owed-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-record-fields-unasserted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: child-progress-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opened every key.
The gating weight is missing test coverage (the detached capture child, the unknown-phase refusal, the composed goto guard)
and two behaviour gaps: Run-Shed's progress sampling order and the plan-ahead mark left set when no record exists.
The LOW keys cover merge-record robustness, the dobby notice and comments lagging the new progress record, and thinner test assertions.
