---
round: 1
ledger:
  - key: failed-account-drop-commit-never-retried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: operator-set-account-in-unmarked-pair-dropped
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: config-notice-skips-account-keys-on-task-landings
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
---

Round 1 raised three findings.

- `failed-account-drop-commit-never-retried` (F1): `dropForkedAccounts` in `internal/loomcli/pawlwiring.go` returns early on a re-run once the keys are gone from disk, leaving the removal uncommitted. It is the one gating finding.
- `operator-set-account-in-unmarked-pair-dropped` (F2): a value set in the pair between Worktree-Create and the first mark is dropped as a fork copy, and the change description's reasoning says no such value can exist.
- `config-notice-skips-account-keys-on-task-landings` (F3): `worktreeOwnBeamKeys` in `internal/landingshed/finalize.go` silences the notice on task landings too, with a comment reason that does not hold for a task.
