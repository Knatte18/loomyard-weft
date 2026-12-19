---
round: 1
ledger:
  - key: rename-step-origin-only-beam-lost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: change-description-refusal-writes-nothing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, both new.

- `rename-step-origin-only-beam-lost` (F1): in `internal/machinecli/sweep_integration_test.go`, the refused collision step pulls hub a's board, so the later rename step no longer starts from a beam that only origin holds.
  The finding gives the fix: push the o-old beam from the second clone inside the rename step, after the refusal.
  It leaves unverified that the step then fails without the origin take-in.
- `change-description-refusal-writes-nothing` (F2): `_lym/landing/summary.md` says the refusal writes nothing, but its pull writes hub a's board.
  Its replacement text depends on whether F1's fix is applied.
