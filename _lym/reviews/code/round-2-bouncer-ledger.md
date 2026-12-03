---
round: 2
ledger:
  - key: failed-account-drop-commit-never-retried
    rounds: [1]
    status: resolved
  - key: operator-set-account-in-unmarked-pair-dropped
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: config-notice-skips-account-keys-on-task-landings
    rounds: [1]
    status: resolved
---

- `failed-account-drop-commit-never-retried`: resolved in round 2.
  `dropForkedAccounts` now commits a removal that a failed commit left behind.
- `operator-set-account-in-unmarked-pair-dropped`: open, LOW.
  An account the operator sets in the beam's pair before its first mark is still dropped as a fork copy,
  and the change description's reasoning does not cover that window.
  The code did not change for it between the rounds.
- `config-notice-skips-account-keys-on-task-landings`: resolved in round 2.
  The notice now skips the account keys on a beam's landing alone.
