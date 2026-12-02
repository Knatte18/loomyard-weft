---
dispositions:
  - id: N1
    disposition: fixed
  - id: C1
    disposition: fixed
---

## Changes

- **N1** (`_lym/plan/09-hubreconcile-walk.md`, the Intent's last-step paragraph): fixed as proposed.
  The step now removes the pair's `jacquard.local.yaml`, which the first walk created, before it writes the new `tapestry.local.yaml`, so the pass creates that file afresh in the failing walk.
  The assertion now reads that `tapestry.local.yaml` holds its bytes and the pair has no `jacquard.local.yaml` file, pinning both restore branches.
  The unparsable `weaver.yaml` and the rest of the step stay.
  Checked against `internal/hubreconcile/walk.go:626-631`, `649-651` and `664-672`: a registered module's absent local file is snapshotted as nil and removed on restore.
  The reviewer's unverified point, that the step fails with `restoreConfig` broken, rests on test code no card has written yet; it is not red-checked this round, since the test does not exist.
- **C1** (`_lym/plan/04-jacquard-motif-modules.md`): fixed as proposed.
  Added the Edit target `internal/runprofile#ReinterpretJacquardBlocks` after `internal/runprofile#jacquardSettings`.
  The runprofile paragraph now says the function's doc comment and its rewrote line name both `loom.discussion` and module `motif` as what the derived block leaves out.
  It also says `TestReinterpretJacquardBlocks` matches rewrote lines by their opening (`internal/runprofile/reinterpret_test.go:31`, `:158`), so no row changes.
- `lym loom validate-plan` reports `ok: true` with only the baseline's informational `create-new-unit` finding.

## Self-check

- fix-claims: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings; nothing left unchecked.
- fix-proposal, LOW: `TestReinterpretJacquardBlocks`'s doc comment (`internal/runprofile/reinterpret_test.go:19`) still says "without loom.discussion" — fixed as proposed: Card 4's runprofile paragraph now says the test's doc comment names module `motif` beside `loom.discussion` too.

## Disputed

None.

## Deferred

None.

## Rulings

None.
