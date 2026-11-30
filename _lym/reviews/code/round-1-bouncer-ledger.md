---
round: 1
ledger:
  - key: local-layer-retired-value-way-forward
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: other-machine-worktrees-not-carried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-blast-radius-mixed-builds
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: both-renames-one-run-settings-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orch-role-no-rule-for-unattended-notice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: research-docs-keep-old-level-name
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 is the first round.
The two MEDIUM findings concern carrying the retired value `unattended` over to `full`:
the proposed command misses the local layer, and the per-worktree handling runs on one machine of a hub only.
The LOW findings cover the change description's blast radius, a missing test row, the orch role's handling of older notices,
and the research documents, where the run's parent has a choice to make.
