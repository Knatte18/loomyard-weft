---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: disputed
    ground: premise false
    rebuttal: "The wait begun in the same read is ended in the same tick. advanceUsageLimitWait runs at wait.go:439, after the held branch and with run.turnStartRead still true, and its first step is endUsageLimitWaitAtTurnStart. Unchanged code therefore types nothing and records the wait ended. The proposed call in the limitWaits case is redundant."
    evidence:
      - internal/shuttleengine/wait.go:439
      - internal/shuttleengine/usagelimitwait.go:155
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## Changes

Commits, one per group of findings that share a changed file:

- `f35df332b` F1, F5 (gatefixer): `holdingStarter` and `seedUsageLimitWait` are gone.
  `recordingStarter` passes `HoldAtUsageLimit` through to the real runner, and `spawn.go` asserts `UsageLimitHolder` on `*shuttleengine.Runner`.
  The shuttlefake kit gains `UsageLimitEngine` and `UsageLimitSignalEngine` (`internal/testkit/shuttlefake/usagelimit.go`), which read a usage limit and answer the account switch false.
  The `TestAwait` rows now drive the hold through the runner's own record: held, not held, a failed hold (run record removed), a wait unended past the timeout, an API-error turn end signal that is held, and a turn start after the limited turn end that holds nothing.
- `96db3a552` F2: `FixPlanAwait` and `FixVerifyAwait` pass `Starter: deps.Starter`.
- `4593a5f28` F4, F7, F8, F9, F3:
  - F4: `observePause` adds the in-memory wait when the record lacks it, and `finishUsageLimitWait` ends the wait in the handle's copy when the record write fails.
    The `beginUsageLimitWait` doc now states what holds.
  - F7: `HoldAtUsageLimit` logs a failed end-of-wait write at Warn and returns `true, nil`.
  - F8: an unended wait's interval ends at no time, so a window clips it at its own end.
  - F9, F3: rows for a pause covering the reset, a send failing once, the API-error watch reading the limit a tick before the hold, a limit line the events file lacks, an engine with no account switch, and a re-send retried on the next call.
    The F3 row covers a turn start in the same read as the limit, and passes on the unchanged code (see Disputed).
- `f74ac2d5a` F6: three rows of `TestStart_UsageLimitedLoadTurnRepeatsTheLaunch`, with a run timeout shorter than the wait (it also asserts the deadline moved), a strand stopped during the wait, and a turn start during it.
- `339f70273` F11: the `AccountSwitcher` doc.
- `d422254ef` F10: two `TestTacklerCall_Rerun` rows, paused time on re-entry and an unreadable pause record, with a `pausedErr` fixture field.
- `6207bb5fc` F12: the `PATTERN-daemon-wakeups.md` bullet.
- `6159d6f1f` F1 follow-up from the self-check: the unended-wait row is named for what it pins.
- Gate repair: two comments broke the line rules, so the `limitedPastTimeout` comment in `await_test.go` is now one sentence per line,
  and the `UsageLimitSignalEngine` doc in `usagelimit.go` is shortened under 120 characters.
- F13: `_lym/landing/summary.md` has `**Blast radius:** agents`; `lym loom validate-description` passes.
  It is under `_lym`, so it is not committed.

`lym gate test` over gatefixer, shuttleengine, sheddriver, websterengine, dobbyengine and the shuttlefake kit: 4245 passed, 0 failed.

### Fixed differently

F1 proposed driving `TimeoutPastTheUsageLimitWaitIsDeadOnIt` through the runner.
That row is removed, with a `Loosened-Check` trailer on `f35df332b`.
Over the shuttlefake reed the runner's re-send never lands, so a wait never ends there and counts to the window's end; the status read `running` at 7204s.
The ended-wait arithmetic stays pinned in shuttleengine: `TestRunner_HoldAtUsageLimit_ASendThatFailsIsTriedAgainOnTheNextCall` asserts 20 minutes while the send fails and 21 minutes once it lands.
The wait rows move the spawn and the scripted clock onto the wall clock, because the runner's clock is not injectable from outside its package; their margins are tens of minutes.

### Red-checks

Each check broke the covered code, ran the test through `lym gate test`, saw it fail, and restored the code; `git diff` shows only the intended changes.

- F1, F5: held-always-false in `holdAtUsageLimit` failed `UsageLimitedTurnEndTheRunnerHoldsIsRunning` and the unended-wait row.
  Dropping `SessionSignalAPIErrorTurnEnd` from `newestTurnEnd` failed `APIErrorTurnEndSignalOfAUsageLimitIsHeld`.
  The turn-start row and the failed-hold row were not red-checked separately.
- F8, F9: an unended wait's interval ending at `End` failed the failed-send test.
  Returning not-held after a failed send failed the same test.
  Dropping the `!found` return failed `ATurnEndTheEventsFileLacksHoldsNothing`.
  Disabling the watch correction failed `ALimitTheAPIErrorWatchReadATickBeforeTheHoldIsNotReSentAsAnAPIError`.
  Letting a failed re-send end the wait failed `AReSendThePaneRefusesOnceIsTypedOnALaterTick`.
- F3: removing `advanceUsageLimitWait`'s turn-start end failed `ATurnStartReadInTheBatchOfTheLimitEndsTheWaitAtOnceWithNoReSend`.
- F6: removing the deadline move in `endLoadLimitWait` failed `AWaitLongerThanTheRunsTimeoutDoesNotEndTheStart`.
  Disabling the liveness return failed `AStrandThatEndsDuringTheWaitLeavesTheStartWithNoLoadTypedAgain`.
- F10: dropping the paused time failed the paused-time row, and returning early on an unreadable pause failed the unreadable row.
- Not red: `APauseCoveringTheRunAtTheResetHoldsTheReSendUntilItLifts` passes without the `run.covered` guard, since `Runner.Send` refuses under a pause.
  `ATurnStartDuringTheWaitEndsItAndTheLoadIsNotTypedAgain` passes with the in-loop `endLoadLimitWait` disabled, since `endLoadHold` ends the wait.
  Both pin the behaviour and stay.
  `TestRunner_HoldAtUsageLimit/AnEngineWithNoAccountSwitchHoldsNothing` was not red-checked, since the break panics the test binary.
- No test was added for F4 and F7, which are not coverage findings.

## Disputed

- F3, `premise false`: the same-read wait is ended in the same tick by `advanceUsageLimitWait` (`wait.go:439`, `usagelimitwait.go:155`).
  The review's claim that no later tick ends it is wrong, because no later tick is needed.
  No code change; the review's test row is added and passes on the unchanged code.

## Deferred

Nothing from the review.
One self-check finding is deferred: an unended wait of a run that a stop, a death or a timeout finalized counts to the window's end with no bound.
Ending such a wait at the stop time or at the capped reset is a design call that affects every caller's deadline, so it belongs to the run's parent.

## Self-check

Every fork returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, LOW: an unended wait of a finalized run counts to the window's end with no bound.
  Deferred: when the wait of a run that a stop or timeout ended ends is a design call (the stop time or the reset), which belongs to the run's parent.
- fix-code-correctness, LOW: the covering row passes for any reset because the wait is unended.
  Fixed: the row is renamed for what it pins, in `6159d6f1f`.
- fix-code-correctness, LOW: the pause row, the load turn-start row and the F3 row pass with their code broken.
  Disposition: known and reported above; each pins behaviour another layer also enforces, so the rows stay.
- fix-proposal, LOW: F7 and F8 together let a wait whose end write keeps failing count without bound.
  Deferred with the first finding above: same decision.
- fix-proposal, LOW: F7's repeated re-send may meet a busy session.
  Disposition: accepted trade-off, documented on `HoldAtUsageLimit`, as the review marked it unverified and acceptable.
- fix-proposal, LOW: the webster awaits' wiring has no test.
  Not a finding by the rubric: it proposes a test the review never asked for, and the fix did not make it worse.
- fix-proposal, LOW: the summary's design text reads as shuttle-level beside the `agents` label.
  Not a finding: the text is not wrong, only narrower than the label.
- fix-proposal, LOW: the wait rows depend on the wall clock, and the ended-wait row is gone.
  Disposition: reported above, since the runner's clock is not injectable from outside its package.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Rulings

None.
