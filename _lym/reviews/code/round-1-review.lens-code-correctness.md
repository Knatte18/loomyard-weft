```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes against concrete inputs.

**Per function or branch: the case I ran, and the verdict**

- `Run.switchAccountAtLimit`, the `limitWaits` branch:
  - The API-error watch read the limited turn end one tick earlier (`cursor >= held.offset`, `pending`, `errors=1`): `pending` is cleared, `errors` drops to 0, `handledOffset` is set and the wait begins. Correct.
  - A failed switch returns `limitUnhandled` with `handledOffset` untouched. Correct.
- Wait loop, held turn end with `limitWaits`, when the read holds both the limited turn end and a turn start past it: `endUsageLimitWaitAtTurnStart` runs first while `usageWait` is still nil and does nothing. The switch then begins a wait. From the next tick `turnStartRead` is false, so nothing ends the wait. It runs to the reset and re-sends a line the session never needed. **Wrong (F1).**
- `beginUsageLimitWait` with the record write failing: `updateRelaunchRecord` restores `run.state`, so `observePause` excludes no wait and the run's own deadline expires during the wait. The comment says only callers' deadlines miss it. **Wrong (F2).**
- `finishUsageLimitWait` with the write failing, on a wait ended early by a turn start: memory and disk both keep the wait unended with `End` at the reset. `observePause` keeps extending the deadline until the reset, and a later Wait restores the wait and re-sends after the reset. **Wrong, failure path only (F3).**
- `restoreUsageLimitWait` with two recorded waits, one unended: `handledOffset` becomes the max offset and the unended wait is restored. Correct.
- `advanceUsageLimitWait`:
  - No wait: returns. Correct.
  - Covered by a pause: waits. Correct.
  - Past `End` with a failing send: retried next tick. Correct, though the deadline exclusion stops at `End` (see F5).
  - Past `End` with a good send: the wait is finished and recorded. Correct.
- `usageLimitWaitEnd`:
  - Zero `ResetsAt`: `readAt + 30m`. Correct.
  - Reset a year out: capped at `readAt + 7d`. Correct.
  - Reset in the past: `End` is before `readAt`, so it is re-sent next tick and the interval counts nothing. Correct.
- `RunState.UsageLimitWaitWithin` for an unended wait whose `End` has passed (send failing, or a held fixer): it counts only up to `End`, not up to `to` as its doc says. **Doc and behaviour differ (F5).**
- `Runner.HoldAtUsageLimit`:
  - Turn end that is no limit: false. Correct.
  - Raw bytes not in the file: false. Correct.
  - Switch answers true: false, nil. Correct.
  - Switch fails: false and the error. Correct.
  - First false answer: the wait is recorded, held is true. Correct.
  - Later call before `End`: true, no ask. Correct.
  - Call after `End` with a good send but a failed record write: returns `(true, err)`. The re-send has gone out, but `gatefixer.holdAtUsageLimit` throws `held` away on any error and judges the turn end as it stands. **Wrong (F4).**
  - Terminal record: `errLeaveRunRecord` gives nil, so it reports held with nothing recorded and asks again on the next poll. Harmless, because the strand-live check ends the fixer.
- `turnEndLineEnd`:
  - Empty raw: not found. Correct.
  - Raw repeated: the newest match. Correct.
  - No trailing newline: the end of the match. Correct.
- `gatefixer.newestTurnEnd`:
  - Missing file: not found. Correct.
  - Offset past EOF: empty, not found. Correct.
  - Parser path where a turn start is newest: not found. Correct.
  - API-error turn end newest: returned. Correct.
- `gatefixer.Await` classify:
  - Held: the asking check is skipped, then strand live, then the timeout extended by the recorded wait. Correct.
  - Hold error: logged, not held. Correct apart from F4.
- `usageLimitWaited` with a missing record: 0. Correct.
- `sheddriver` `extendDeadline`:
  - Pause unreadable and wait readable: extends by the wait. Correct.
  - Empty guid: the wait is skipped. Correct.
  - A usage wait that overlaps a pause: `paused + waited` counts the overlap twice. **Wrong (F6).**
  - `writeMarker=false`: only the attempt is rewritten. Correct.
- `sheddriver` `settleExisting` re-entry:
  - Marker owned, deadline passed, wait long enough: the marker deadline is updated and the call attaches for the remainder. Correct.
  - Wait too short: stops. Correct.
  - No marker: `attempt.StrandGUID` is used and the attempt record extended. Correct.
- `shedarbiter` `extendDeadline` and `settleExisting`: same as the tackler, without the pause term. Correct.
- `shedarbiter` `concludeWait` loop:
  - Timeout extended, re-attach finds nothing: hand-on missing. Correct.
  - Re-attach times out again with no new wait: not extended, so stop and hand-on timeout. Correct; the loop always ends.
  - `extendDeadline` write error: returns the error without stopping the strand, as the tackler already did. Accepted.
- `dobbyengine.agentDeadline`:
  - Error: the deadline stands. Correct.
  - Wait of 20m: deadline + 20m. Correct.
- `beamcli` `runnerAgentShuttle.UsageLimitWaitWithin`: shares the runner's `once` initialisation and returns its error. Correct.
- `loadturn`:
  - `usageLimitRead`, then a sleep of at most one poll interval, then a retype at the reset: `endLoadLimitWait` moves the deadline and `deadlineExcluded` together. Correct.
  - A turn start during the wait: the next loop ends the wait with no retype. Correct.
  - Busy at retype: backoff and retry with the wait kept. Correct.
  - Earlier API errors and a later limit wait: `limitWaited` is subtracted from the hold. Correct.
  - Signal and Stop event for the same limit in one read: one ask and one wait. Correct.
- `observePause` with a deadline already moved by the load path: the deadline and `deadlineExcluded` stay in step and the next tick nets to zero. Correct.

**Findings**

F1:
- Severity: MEDIUM. Class: design.
- Location: `internal/shuttleengine/wait.go:330-370`.
- Summary: when one read holds a limited turn end followed by a turn start, the switch begins a wait that nothing ends. It runs to the reset (up to 7 days) and then re-sends the resume line to a session that already went on. It also extends the deadline of every caller, and its own, for that whole span.
- Evidence: `endUsageLimitWaitAtTurnStart` runs before the held branch, at `wait.go:334`. The `limitWaits` case at `wait.go:366-370` begins the wait even when `run.turnStartRead` is true; it skips only `beginHeldWait`. `advanceUsageLimitWait` ends a wait at a turn start only through `run.turnStartRead` of a later tick (`usagelimitwait.go`, diff 006 lines 573-596).

F2:
- Severity: MEDIUM. Class: design.
- Location: `internal/shuttleengine/usagelimitwait.go` `beginUsageLimitWait` (diff 006 lines 532-543).
- Summary: when the record write fails, the run's own Wait deadline also misses the wait, so the run ends `OutcomeTimeout` during a long wait. The comment claims only callers' deadlines miss it. On the load path, the next Wait's first `observePause` also pulls back the deadline the load wait had moved out.
- Evidence: `updateRelaunchRecord` restores `run.state` on error (`stop.go:92-94`). `observePause` reads the waits only from `run.state` (`wait.go:514-518`). `endLoadLimitWait` adds the wait to `deadlineExcluded` (`loadturn.go:400-408`).

F3:
- Severity: LOW. Class: design.
- Location: `internal/shuttleengine/usagelimitwait.go` `finishUsageLimitWait` (diff 006 lines 545-554).
- Summary: when the end-of-wait write fails, `End` stays at the reset in memory and on disk. Every deadline keeps moving out until the reset, and a later Wait restores the wait and re-sends after a turn already began.
- Evidence: the same restore-on-error at `stop.go:92-94`, and `restoreUsageLimitWait` (diff 006 lines 559-570).

F4:
- Severity: LOW. Class: design.
- Location: `internal/gatefixer/await.go:145-150` and `usagelimitwait.go` `HoldAtUsageLimit` (diff 006 lines 680-682).
- Summary: `HoldAtUsageLimit` returns `(true, err)` after a successful re-send whose record write failed. `holdAtUsageLimit` drops `held` on any error, so `Await` judges the just-resent turn end as asking and ends the fixer.
- Evidence: `await.go:145-150`, and `return true, fmt.Errorf(...)` in diff 006 line 681.

F5:
- Severity: LOW. Class: design.
- Location: `internal/shuttleengine/usagelimitwait.go` `RunState.UsageLimitWaitWithin`, `Runner.UsageLimitWaitWithin` and the doc in `doc.go` (diff 006 lines 480-484 and 609-611).
- Summary: the doc says "A wait still running counts up to to", but an unended wait counts only up to its stored `End`, the capped reset. A wait held past `End`, by a failing re-send or by a fixer still held after its reset, stops counting while it still holds.
- Evidence: `usageLimitIntervals` uses `wait.End` (diff 006 lines 487-492), and `pauserecord.Excluded` clips to `End` (`record.go:276-304`).

F6:
- Severity: MEDIUM. Class: design.
- Location: `internal/sheddriver/tackler.go` `extendDeadline` (diff 005 lines 111-131).
- Summary: the tackler adds paused time and usage-limit wait time as a plain sum. A pause during a wait is counted twice, so the deadline moves out by more than the time the tackler did not work. The run's own `observePause` takes the union of the same intervals, and the focus asks that overlapping waits not be double-counted.
- Evidence: `deadline := attempt.SpawnedAt.Add(c.deps.Settings.Timeout + paused + waited)` (diff 005 line 129), against `pauserecord.Excluded(slices.Concat(...))` at `wait.go:517`.

**Tool calls**
1. `tackler.go` 175-200, `call.go` 178-195 and `Runner.newSendContext`: the `settleExisting` fallthrough and whether `Runner.Send` honours a pause, neither shown in full in the diff.
2. Deadline and `SpawnedAt` assignments in `call.go` and `tackler.go`, and `errLeaveRunRecord` handling in `rundir.go`: to confirm a stored deadline equals spawn + timeout, and what a terminal record returns.
