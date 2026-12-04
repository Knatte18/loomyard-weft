---
round: 2
ledger:
  - key: farm-local-rerun-build-untested
    rounds: [1]
    status: resolved
  - key: merge-danger-door-wire-format
    rounds: [1]
    status: resolved
  - key: farm-build-per-run-not-once
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: farm-build-sees-tier-env
    rounds: [1]
    status: resolved
  - key: farm-build-failure-read-as-tier
    rounds: [1]
    status: resolved
  - key: placement-history-farm-wall-holds-build
    rounds: [1]
    status: resolved
  - key: shared-build-once-per-call-text-stale
    rounds: [1]
    status: resolved
  - key: farm-guide-shared-build-routing-missing
    rounds: [1]
    status: resolved
  - key: summary-line-wall-passage-farm-build
    rounds: [1]
    status: resolved
  - key: farmbar-build-only-case-outside-table
    rounds: [1]
    status: resolved
  - key: local-rerun-build-failure-message
    rounds: [1]
    status: resolved
---

Round 1 raised eleven findings; round 2 confirmed ten resolved.
The local rerun's build now has coverage in two rows of `TestRunFarmFallsBackAndRerunsLocally`.
The farm build's env, failure attribution, history wall, docs and merge-danger door were fixed.
The one open item is the decision on whether a build per farm run satisfies "build once on the farm host".
It is the run's parent's to rule, and the record holds no added entry on it.
