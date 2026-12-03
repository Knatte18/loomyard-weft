---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposal keeps Flow.Seat as the retile's call, but Retile calls seatUntiled directly and Flow.Seat's only production caller was SeatAfterClose, so Flow.Seat is deleted with it, as is seatUntiled's busy result that only Flow.Seat read. The rest is carried out as proposed; RoleWindowWatch had no user but the watch registration and the subject end's spared list, so it is removed too."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed ArmVerbBudget of 10 s does not leave the 7 s unload tail (unloadWait 2 s plus callTimeout 5 s) inside armTimeout of 15 s, so the budget is 7 s."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- F1 (`8378bc1d5`): `internal/configreg/configreg_test.go` expects the desktop module's machine keys without the two `tiling.min_tile_*` keys.
- F4 (`6b74f37b4`): the grid wording is gone from the three doc comments.
- F5 (`fc34cc856`): `Runner.Arm` writes the plugin name back to the loaded-script record when the unload after a non-armed report fails.
  No test is added, as the finding is no coverage gap.
- F2, F3, F6, F7 (`2db620ecb`):
  - F2: removed the close watch, `Flow.Seat`, the `watch-window` verb, `Request.WhenPlaced`, `RoleWindowWatch` and their tests.
    Updated the package docs, `docs/overview.md`, `PATTERN-daemon-wakeups`, its file list in `cmd/lym/daemonwakeups_test.go` and the change description.
    `TestFlow_Seat` is now `TestFlow_SeatUntiled` and drives `seatUntiled` over a queried snapshot.
    A watch process registered by an older binary is now ended by the hub owner's subject end instead of spared.
  - F3: the `next` step never counts past the last desktop.
  - F6: `ArmVerbBudget` (7 s) bounds `ArmDesktop` in the arm verb.
  - F7: removed the duplicate arm-report assertion.
- F8: the change description's blast radius is `windows`.
  `lym loom validate-description` passes after the last edit.
- Self-check wording (`51d0afd8c`): the `next` mode's comments and template line allow for the last desktop.

### Red checks

Run once with the covered code broken (tier0), then restored; `git diff` was empty afterwards.

- `TestPlan/NextFromTheLastDesktopTakesItsFreeTile`: failed with tile -1 with the clamp removed.
- `TestPlan/NextFromAFullLastDesktopGoesUntiledOntoIt`: failed with `Overflowed:false` when the untiled placement did not set it.
- `TestFlow_Place/EveryDesktopFromTheStartFullPutsTheWindowUntiledOntoTheLast`: failed on a recorded home d3 under the same break.
- `TestFlow_SeatUntiled`: two rows failed on the last desktop when seated windows were not recorded.
- `TestModules_EveryTemplateKeyClassified/desktop`: failed on the machine keys with `buttons` dropped from the desktop categories.
- `TestEndSubject_EndsTheRunsThenTheSubjectAndItsDobbyLast`, hub owner row: failed with the Slack relay dropped from the spared roles.

### Gate

The tier0 and tier1 runs over the changed packages, with guards, pass except one guard:
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` reports `internal/fabricengine.createArchiveTag` (`internal/fabricengine/archive.go:111`).
This branch changes nothing under `internal/fabricengine`; the test was not run on the parent branch.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW (`next` wording stale after the clamp): fixed as proposed.
- fix-consistency, LOW (`homeIsCounted` and `countsHome` comments): fixed as proposed, merged with the finding above.
- fix-affected-set, LOW (the same stale `next` wording): fixed as proposed, merged with the finding above.

## Disputed

None.

## Deferred

No review finding is deferred.
The `createArchiveTag` guard failure named under Gate is outside this round's write surface;
it closes with a change to `internal/fabricengine` by whoever owns it, should the parent branch not already carry one.

## Rulings

None.
