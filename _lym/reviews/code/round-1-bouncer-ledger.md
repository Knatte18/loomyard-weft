---
round: 1
ledger:
  - key: machine-move-way-forward-omits-board-dir-clause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: configengine-doc-moved-keys-only-reconcile
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: intake-unread-level-case-contradicts-subtest-name
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three LOW consistency findings, none gating.

- `machine-move-way-forward-omits-board-dir-clause` (F1): `machineMoveWayForward` in `internal/configengine/layers.go` leaves `boardDirWayForwardClause` off the machine-key branch.
- `configengine-doc-moved-keys-only-reconcile` (F2): `docs/shared-libs/configengine.md`, section Moved keys, does not cover the machine layer's refusal.
- `intake-unread-level-case-contradicts-subtest-name` (F3): the `unreadLevel` case in `internal/dobbyengine/intake_test.go` asserts a line owed with no fresh note and does not show it going out.
