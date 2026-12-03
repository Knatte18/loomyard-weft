---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds and the hand-written row is gone. Three parts of the proposal were changed. Counting the per-window list-panes calls after the kill would count none, since on a gone session the session-wide listing in shellWindow fails first, so the new step asserts the whole call sequence. The header says relisting in place of dropping listing, because FailedRelistAfterAMoveIsReturned still injects a listing failure. A second real-server case ends the session after the session-wide listing answers, so the pane listing error that the removed row reached stays covered."
  - id: F2
    disposition: fixed
---

# Round 2 fixer report

## Changes

- **F1** (`e6d9926c7`, `ef711d403`): removed the `FailedFirstListingIsReturned` row and its `listErr` field from `listreconcile_test.go`, and reworded that file's header.
  `TestListReconcilePanesLocked_BreaksAStrandOutOfTheShellWindowOnRealTmux` now ends with two calls against a real server.
  The first has the session killed right after the session-wide listing answers, and fails at the shell window's pane listing.
  The second runs on the gone session, and fails at the session-wide listing.
  Each requires an error and the exact tmux call sequence.
  The unverified facts: the recording fake names the session-wide listing `sessionListVerb` and the per-window one `list-panes` (`faketmux_test.go`, `callVerb`).
  - Red check, `shellWindow`'s error ignored in `listReconcilePanesLocked`: the test ran and failed with `tmux calls with the session ending = [list-panes-session list-panes], want [list-panes-session]`.
  - Red check, the first `listPanes` error ignored: the test ran and failed with `[list-panes-session list-panes list-panes-session], want [list-panes-session list-panes]`.
  - Both breaks were restored, and `git status` was clean afterwards.
- **F2** (`_lym/landing/summary.md`, not committed): added the reason for the `062712a75` before side under Measurements.
  The unverified fact was read in the diffs, not run: `8808bc6de` adds the two autonomy pins in `bindings.go`, and `17021a0ea` and `062712a75` raise the expected `set-option` counts by two and make the click recorders ignore `beam`.
  `lym loom validate-description` passed after the edit.

- **Gate repair** (`9b46e82f8`): the verify run failed `internal/beamcli` at tier 1 outside any test,
  because a `loom pusher` process for the pair `b` of `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn` was still running when the package ended.
  The test's real `config` writes start a detached pusher, so the test now sets `FABRIC_SKIP_PUSH=1`, under which none starts.
  No assertion changed.

Gates: `lym gate test --tier 0 --tier 2 ./internal/reedengine` passed after the last `reedengine` change (1303 passed, 0 failed, 1 skipped).
`lym gate test --tier 1 ./internal/beamcli` passed after the gate repair (347 passed, 0 failed, 0 skipped).

## Self-check

- fix-code-correctness, LOW, the first `listPanes` error return lost its test with the removed row: fixed with own change (`ef711d403`). The lens proposed recording the limit; a real server can be driven into the case, so the step was added.
- fix-proposal, LOW, same gap as above: fixed with own change, merged with the line above.
- fix-consistency: no findings.
- fix-affected-set: no findings.

The lens reports describe the F1 test as of `e6d9926c7`.
`ef711d403` was made after the fork pass and was checked by the gate and the red checks only.
`9b46e82f8` was made after the fork pass too, and was checked by its gate only.

## Disputed

None.

## Deferred

None.

## Rulings

None.
