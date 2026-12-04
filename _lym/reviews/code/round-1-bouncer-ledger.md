---
round: 1
ledger:
  - key: farm-local-rerun-build-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-wire-format
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-build-per-run-not-once
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: farm-build-sees-tier-env
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-build-failure-read-as-tier
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: placement-history-farm-wall-holds-build
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shared-build-once-per-call-text-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-guide-shared-build-routing-missing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-line-wall-passage-farm-build
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmbar-build-only-case-outside-table
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: local-rerun-build-failure-message
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round; every finding is open.
The one gating item is the missing test for the build that precedes a local rerun of a `shared_build` tier.
The other items cover the change description's merge-danger door, how a farm build differs from a local one
(count per call, env, failure attribution, wall in placement history), and docs and test layout that lag the change.
The build-per-run question is a decision for the run's parent.
