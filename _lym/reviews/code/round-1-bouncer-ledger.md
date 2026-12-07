---
round: 1
ledger:
  - key: bench-pair-guard-widened-for-driver
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: overview-profile-list-omits-driver
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: board-policy-trial-rule-research-only
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: roleguard-comments-research-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-role-guard
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised no BLOCKING or design finding.
The bench-pair guard widening for driver runs is left to the run's parent to keep or revert.
The roleguard comment and blast radius findings apply only if the widening is kept.
The overview list and the board policy trial rule do not yet cover `driver` as reviewed.
