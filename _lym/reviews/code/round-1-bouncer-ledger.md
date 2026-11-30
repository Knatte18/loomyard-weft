---
round: 1
ledger:
  - key: proc-start-ticks-no-independent-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: earlier-process-late-child-counted-as-this-run
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: tick-boundary-and-grace-wait-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-states-unproven-cause
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 opened every key.
The gating one is the missing independent check of the process start-time read in `internal/testkit/tmuxkit`.
The late-child key changes which processes count as belonging to an earlier run, so its fix needs a fresh review.
The other keys are a test gap on the same leftover logic and an overstated cause in `_lym/landing/summary.md`.
