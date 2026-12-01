```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**

shuttleengine, `Wait`:
- A false switch holds the turn end uncounted past the run's deadline and re-sends it once after the reset: pinned by `TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut/ATurnEndIsHeldUncountedPastTheDeadlineAndReSentOnceAfterTheReset`. The same row also pins that `observePause` excludes the recorded wait from the deadline.
- A reset a year out is capped at seven days: pinned by `…/AResetAYearOutIsReSentSevenDaysAfterTheLimit`.
- A limit that states no reset waits `UsageLimitFallback`: pinned by `…/ALimitThatStatesNoResetIsReSentTheFallbackAfterIt`.
- Another limit starts another wait: pinned by `…/AnotherLimitAfterTheReSendStartsAnotherWait`.
- A stop during the wait ends the run: pinned by `…/AStopDuringTheWaitEndsTheRun`.
- A turn start during the wait ends it with no re-send: pinned by `…/ATurnTheSessionTakesUpDuringTheWaitEndsItWithNoReSend`.
- `restoreUsageLimitWait` carries an unended recorded wait into a later Wait, with no new ask and no API-error count: pinned by `…/AnUnendedWaitTheRecordHoldsGoesOnInALaterWaitWithNoNewAsk`.
- No re-send while a pause covers the run (`advanceUsageLimitWait`, `run.covered`): **none**.
- A failed re-send is tried again on a later tick (`advanceUsageLimitWait` send-error branch): **none**.
- `switchAccountAtLimit` clears an API-error watch that had already read the turn end (`watch.pending && watch.cursor >= held.offset`): **none**. In every row the hold reads the turn end before `retryAPIError` does.

shuttleengine, load path:
- A false switch holds the load until the fallback, records the wait and types the load again: pinned by `TestStart_UsageLimitedLoadTurnRepeatsTheLaunch/ASwitchAnsweringFalseHoldsTheLoadUncountedUntilTheResetAndTypesItAgain`.
- The run's deadline passing during a load wait: **none**. The spec's timeout is one hour, longer than the 30-minute wait, so the deadline move in `endLoadLimitWait` is not pinned.
- A stop during a load wait (liveness read every poll): **none**.
- A turn start read during a load wait ends it: **none**.
- `limitWaited` subtracted in `heldDeadline` and `endLoadHold` when API errors and a limit wait mix: **none**.

shuttleengine, `Runner.HoldAtUsageLimit` and `UsageLimitWaitWithin`:
- Fixed account is held and the wait recorded; a switch that moves the worktree holds nothing; a failed switch returns its error; a turn end that is no limit holds nothing: pinned by `TestRunner_HoldAtUsageLimit`, one row each.
- One re-send at the capped reset, with no second ask: pinned by `TestRunner_HoldAtUsageLimit_ReSendsOnceAtTheCappedReset`.
- A turn-end line the events file lacks, an engine with no switch, a failed send retried on the next call, and a terminal record left alone: **none**.

claudeengine:
- `UsageLimitFallback` moved into shuttleengine: pinned by `TestClaude_SwitchAccount/AHitWithNoStatedResetBlocksForThirtyMinutes`.

sheddriver tackler:
- A timed-out wait extends the deadline by the usage-limit wait: pinned by the SpawnPath row "timeout over a usage-limit wait re-attaches…" (its deadline assertion is at `tackler_test.go:468`).
- An unreadable wait counts as none: pinned by the SpawnPath row and the Rerun unreadable row.
- Re-entry extends before the marker check, with a long wait, a short wait, and no marker: pinned by the Rerun rows for each.
- Re-entry now also extends by **paused** time: **none**. No Rerun row sets `f.paused` (`tackler_test.go:313`, `341` are SpawnPath rows only).
- An unreadable pause record now counts as zero and still extends by the wait, where it used to return false: **none**. The fixture's `PausedWithin` never errors (`tackler_test.go:189`).

shedarbiter:
- Re-entry extension, with a marker and with none: pinned by the two new `TestCall_Rerun` rows.
- A timed-out wait attaches again for the remainder, and a missing arbiter or an unreadable wait is handled: pinned by the three new `TestCall_VerdictOutcomes` rows.

dobbyengine:
- Describe and tidy deadlines extended by the wait, and left as stored when the wait is unreadable: pinned by the new `TestDescribeStep` and `TestCountLandingsAndTidy` subtests.

gatefixer:
- Held, not held, and a failed hold read as not held: pinned by `TestAwait` rows `TurnEndAHolderHoldsIsRunning`, `TurnEndAHolderDoesNotHoldIsAsking` and `FailedHoldCountsAsNotHeld`.
- The timeout is extended by the recorded wait: pinned by `UsageLimitWaitCoveringThePastTimeoutKeepsFixerRunning` and `TimeoutPastTheUsageLimitWaitIsDeadOnIt`.
- The `SessionSignalParser` branch of `newestTurnEnd` (an API-error turn end reaches the holder; a newer turn start means no turn end): **none**. `appendTurnEnd` drives only the ParseEvents path (`await_test.go:20-31`).
- The production Starter (`*shuttleengine.Runner`) has the `UsageLimitHolder` capability: **none**. Nothing outside gatefixer names `UsageLimitHolder`, and there is no compile-time assertion.

**Findings**

1. **MEDIUM**, design, `internal/gatefixer/strand.go:256-288` (`newestTurnEnd`): the `SessionSignalParser` branch has no test row.
   - That branch is how a Claude usage limit, an API-error turn end, reaches `HoldAtUsageLimit`.
   - Dropping `SessionSignalAPIErrorTurnEnd` from its switch would fail no test.
   - Evidence: `await_test.go:20-31`, where `appendTurnEnd` sets only `fx.engine.Events` and a ParseEvents line.
2. **MEDIUM**, design, `internal/gatefixer/await.go:137` (`holdAtUsageLimit`): nothing pins that the production Starter has the capability.
   - The hold runs only if `deps.Starter.(UsageLimitHolder)` succeeds on `*shuttleengine.Runner`.
   - Renaming the method or changing its signature would quietly turn the hold off with every test green.
   - Evidence: a grep finds `UsageLimitHolder` only in the gatefixer declaration files and in `fixture_test.go:42`.
3. **MEDIUM**, design, `internal/shuttleengine/loadturn.go:265-277, 400-423`: the load-path wait has no rows for the deadline passing during it, a stop during it, or a turn start ending it.
   - The acceptance criteria ask that a run whose deadline passes during the wait does not end; the load row's timeout is one hour, longer than the 30-minute wait.
   - Evidence: `accountrelaunch_test.go:720` (`Timeout: time.Hour`) and `:770-789`.
4. **LOW**, design, `internal/shuttleengine/usagelimitwait.go:597-602` (`advanceUsageLimitWait`): no row covers a pause holding the re-send, or a failed re-send being tried again on a later tick.
   - Evidence: the rows in `usagelimitwait_test.go:261-381`.
5. **LOW**, design, `internal/shuttleengine/accountrelaunch.go:88-93`: no row reaches the branch that clears an API-error watch which had already read the turn end.
   - Evidence: `runLimitWait` seeds the limit line before the first tick, so the hold always reads it first (`usagelimitwait_test.go:209`).
6. **LOW**, design, `internal/sheddriver/tackler.go:111-131` (`extendDeadline`): two changed behaviours have no row.
   - On re-entry the deadline now also moves out by paused time.
   - An unreadable pause record no longer stops the extension.
   - Evidence: `tackler_test.go:189` (`PausedWithin` never errors) and no Rerun row setting `f.paused`.
7. **LOW**, design, `internal/shuttleengine/usagelimitwait.go:651-682` (`Runner.HoldAtUsageLimit`): no rows for a turn-end line the events file lacks, an engine with no switch, or a failed send retried on the next call.
   - Evidence: `usagelimitwait_test.go:408-411`.

Tool calls:
- One grep over `appendTurnEnd`, `UsageLimitHolder` users and `paused` in `tackler_test.go`: my context lacked the gatefixer test helper's body, the repo-wide users of `UsageLimitHolder`, and which tackler rows set paused time.
