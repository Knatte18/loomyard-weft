---
round: 1
ledger:
  - key: moved-value-reencoding-changes-meaning
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: move-commit-takes-uncommitted-prime-edits
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unordered-pushes-lose-value-on-other-machines
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-older-build-claim
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: move-skip-and-failure-paths-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: default-denied-pass-branches-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: config-layers-rule-line-contradicts-carve-out
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: moved-env-marker-expands-against-other-env
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: move-notice-wrong-after-failed-board-commit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: default-set-of-existing-value-not-refused
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hub-default-parse-error-path-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opened every key.

The main cluster is the walk step that moves per-task beam settings from the hub's default `beam.yaml` into the prime's:
what a value means after the move, what the move commit takes in, how it reaches other machines, and which paths are tested.
The rest concerns the `--layer default` refusal, the change description and one pattern background file.

The cross-machine window is the parent's to rule: accept it and state it, or defer the board drop.
The change description's older-build claim depends on that choice.
