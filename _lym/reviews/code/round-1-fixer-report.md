---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Proposed reserve of one armScriptLockWait is replaced by armRequeryWait plus armScriptLockWait, with the re-query bounded to armRequeryWait, since the re-query and the arm both take the script lock and one reserve left the arm no room. A re-query that fails while ctx lasts no longer returns the wrapped error but keeps the earlier snapshot; only a ctx that ended returns it wrapped, as proposed."
  - id: F2
    disposition: fixed-differently
    reason: "The give-up path queries KWin again as proposed, but a failed re-query while ctx lasts logs and keeps the pre-wait snapshot instead of returning the proposed wrapped error, which would have made a give-up path that could not fail before fail the arm."
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

## What changed

- `internal/kwinplace/arm.go`, F1 and F2 (commits `6eda78724`, `1c88606ca`):
  - `awaitParentBeforeLaunch` clamps the wait's deadline to the ctx deadline minus the room the re-query and the arm need, and skips the wait when none is left.
  - The wait's give-up message reports the wait actually allowed.
  - KWin is queried again after every wait, settled or given up, within `armRequeryWait`.
  - A failed re-query while ctx lasts logs a warning and keeps the earlier snapshot.
  - Errors that end the arm carry the step that failed and keep `%w`; the first query of `ArmDesktop` is wrapped the same way.
  - The doc comment names both paths.
  - Row `AParentThatNeverSettlesCountsFromAStandInReadAfterTheWait` of `TestFlow_ArmDesktop` replaces `AParentThatNeverSettlesCountsFromAStandIn`.
    A parent window shows on d3 during the wait, and the arm goes to d3 under mode next.
    Red-check: with the give-up path returning the pre-wait snapshot, the row failed with `desktop:d2` against the wanted `d3`.
- `internal/kwinplace/runner.go`, `flow.go`, `prelaunch.go`, F3 (commits `8105e7026`, `eedbe7a19`):
  - `Runner.Disarm` reads `isScriptLoaded` before the unload, twice one poll apart, and returns `ErrScriptMissedWindow` when the script is still loaded.
    The error is bare when the unload worked and joined with the unload error when it failed.
  - `Flow.disarm` logs a warning naming the worktree and the title the script matched on.
  - `disarmUnlaunched` ignores the bare sentinel, since a script armed for a launch that failed is loaded by design.
  - Tests: `DisarmOfAScriptThatUnloadedItselfIsNoMissedWindow` in `TestRunner_Arm` (rows `AlreadyGone`, `StillUnloadingOnTheFirstRead`), `ANextRunLeavesTheKeptScriptAndDisarmUnloadsIt` now expects the sentinel, and `TestFlow_PlaceLogsAnArmedScriptThatNeverSawItsWindow`.
    Red-checks: with the grace cut to one read, `StillUnloadingOnTheFirstRead` failed with `Disarm() error = ... want nil`;
    with the `errors.Is` case of `Flow.disarm` broken, the log test failed on the missing line.
- The gate (`lym gate test ./internal/kwinplace`, tier0) passes, and `lym loom lint-comments` is clean.

## Self-check

- fix-consistency, MEDIUM: warning text claims a placement follows the launch, false when the window never showed. Fixed as proposed: the text now holds on both paths.
- fix-consistency, LOW: give-up message reports the unclamped `parentWait`. Fixed: the waiter's `parentWait` is the wait actually allowed.
- fix-consistency, LOW: first query of `ArmDesktop` returned unwrapped. Fixed: wrapped with its step.
- fix-code-correctness, LOW: same warning-text finding as fix-consistency's MEDIUM. Merged, fixed.
- fix-code-correctness, LOW: clamp reserves one lock wait for two. Fixed differently, with F1 above.
- fix-proposal, MEDIUM: the re-query on the give-up path can fail the arm. Fixed with F2 above: the earlier snapshot stays.
- fix-proposal, MEDIUM: same reserve finding as fix-code-correctness. Merged, fixed with F1 above.
- fix-proposal, LOW: warning text. Merged with the above, fixed.
- fix-proposal, LOW: a script whose own unload failed looks like a missed window. Fixed differently: the sentinel and the log say the script was still loaded when disarmed and did not move the window, which holds either way; no further signal exists in `isScriptLoaded`.
- fix-affected-set, LOW: `disarmUnlaunched` logged the sentinel for every failed launch. Fixed as proposed.

No fork returned without a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
