---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1**: `pausedSettled` replaces `pausedRestoreOwed` and `pausedToRestore`.
  `restorePausedRuns` restores each run paused before the process started, once per process, and retries a failure.
  The `doc.go` bullets, the comments and `_lym/landing/summary.md` say so, the re-exec effect included.
  `RunView.PausedSince` is filled by `statusRunView` and `d.started` is set in `Run`, as the finding says.
  The changed `TestParkedRuns` subtest was red-checked twice:
  without the `Before(d.started)` condition it failed on `paused-since-start` being restored,
  and without the `pausedSettled` check it failed on repeated restores.
- **F2**: `openOwnWindowLocked` also selects the new agent window when the current window carries `@lym_paused`, through `viewerOnPausedWindowLocked`.
  The fix selects the agent window itself, so it does not depend on which window tmux picks when the paused one closes.
  The scripted tmux's answer for the new format leaves the existing `testOpenOwnWindowLocked` rows passing.
  The help and flag text of `lym shuttle run` name the paused window too.
  No test was added for this case.
- **F3**: `OpenPausedWindow` also takes the viewer when no client is attached; a failed listing is logged and keeps the old conditions.
- **F4**: `Deps.RestorePaused` returns `(restored bool, err error)`, and `restore paused` is logged only when true.
- **F6**: the "To check by hand" section names both changed tests with their calls.
  Both passed when run after the fixes to F1, F2, F3, F4, F7, F8 and F9; the later commits change comments and docs only.
- **F7**: the `--anchor hidden` refusal, the `spec.go` refusal and the two `ownwindow.go` comments are reworded.
  The changed literal in `TestCommand_Run_FlagValidation` was red-checked: with the old message the `AnchorHidden` case failed.
- **F8**: the `Waiter.Notify` and `heldLine` comments are reworded.
- **F9**: `docs/overview.md` lists `lym tender held` and names the restore as a second trigger of the Open-Window command.

## Self-check

- fix-code-consistency, LOW, `tendercli/cli.go` header omits `held`: fixed.
- fix-code-consistency, LOW, `RestorePaused` comment names one of two false cases: fixed.
- fix-code-consistency, LOW, `docs/overview.md` ties the restore to a hub start only: fixed.
- fix-code-correctness, LOW, `RestorePaused` comment (same as above): fixed.
- fix-code-correctness, LOW, `docs/overview.md` restore trigger (same as above): fixed.
- fix-proposal, LOW, `docs/overview.md` restore trigger (same as above): fixed.
- fix-proposal, LOW, `RestorePaused` comment (same as above): fixed.
- fix-proposal, LOW, summary's "last check" wording goes out of date: fixed.

Every fork returned a report.

## Disputed

## Deferred

## Handed to the parent

## Rulings
