---
round: 1
ledger:
  - key: gate-slot-parity-list-bullet-order
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: tiers-lint-config-load-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tierlint-skips-fewer-directories-than-guard
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tierlint-error-paths-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tiers-step-enabled-for-no-hub
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings on the opt-in `tiers` lint step, none BLOCKING.
The gating one is the missing test that a config listing `tiers` loads.
The others are a misplaced bullet in `pattern/PATTERN-gate-slot.md`,
a skipped-directory set narrower than the whole-tree guard's, and untested error paths.
The last is that no hub enables the step, which the review leaves to the run's parent.
