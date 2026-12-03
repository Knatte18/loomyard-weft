---
round: 1
ledger:
  - key: worktree-rename-reads-uncommitted-letter-list
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: run-settings-carry-through-account-rename-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dobbyengine-doc-account-bullet-splits-autonomy-bullet
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The gating items are the worktree `beam.yaml` rename relying on the board's working letter list when the hub-wide step did not commit it,
and the missing assertion that an entry's `run_settings` survive an account-only rewrite.
The other two are a misplaced package-doc bullet and a blast radius in the change description that names too little.
