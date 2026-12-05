---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, commit `561771bef`: `TestWatcher_ExitedSessionRelaunchesTheOrch` gains the row `AnExitedStrandOfABeamOwnedElsewhereIsStoppedNotRelaunched` (new `ownedElsewhere` field).
  The row asserts the tick ends, no restart ran, the launched strand was stopped once, and `WatcherExit` starts with "owned by machine there".
  Red-checked: with the `ownerTick` call removed from `strandNotLive`, the row failed with `Tick = false, <nil>; want done true`; the call is restored and `git diff` was empty.
- F2, commits `5aaa1ebb8` and `b94ef4704`: `strandNotLive` logs the relaunch line only when the returned strand differs from the persisted one, and otherwise logs that the relaunch was dropped.
  The second commit applies the same check to `restartOnTurnEnd`, the twin a self-check lens named, whose `Resume` and `Fresh` restarts drop the same way.
  No test was added: the finding is a log line, not a coverage gap.
- F3, commit `d0e8a8261`: `TestRenderPointers_OneLineNamingTheirPaths` no longer wants "`lym area stop`"; the beam row keeps "`lym beam stop payments`", the prime row's want list is empty, and the separate no-"lym beam stop" check stays.
  Red-checked: with `RenderExitRelaunchNote` filling the beam marker with "" instead of the slug, the beam row failed with the missing "`lym beam stop payments`"; restored, `git diff` empty.

Gate: `lym gate test ./internal/orchengine` passed 428 of 428 at tier0 after the last change.
`lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the twin log in `restartOnTurnEnd` still logged a dropped restart as done; fixed as proposed in `b94ef4704`.
- fix-proposal, LOW: the strand comparison logs a replaced strand, where another caller saved a new one, as a relaunch; not changed.
  The orch was relaunched in that case, by the other caller, so the line is true, and telling the cases apart needs `OrchRestart`'s contract widened beyond this finding.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
