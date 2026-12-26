---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## What changed

- **F1** (commit `7c99b8b33`): `readEdits` in `internal/shedarbiter/edits.go` builds the branch-switch problem through the new `headPlace`,
  so an empty branch reads as `a detached HEAD`.
  No test changed.
- **F2** (commit `0bd697d03`): `TestCall_Edits` in `internal/shedarbiter/call_test.go` no longer asserts that a moved detached HEAD reads no commits.
  The commit carries a `Loosened-Check:` line.
  Red check of the row `a resume after a commit on a detached HEAD hands on`, with the detached check in `readEdits` disabled:
  it ran in tier0 and failed with verdict `resume` where `hand-on` was wanted, the commit listed where none was wanted, and reason `fixed the gate`.
  The break is restored.

Each commit passed `lym gate test --guards ./internal/shedarbiter` and the comment lint first.

## Self-check

No fork reported a finding.

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings.
- `fix-proposal`: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
