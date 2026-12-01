---
verdict: BLOCKING
prior:
  - id: F14
    status: open
    answer: "No commit of the range carries a Pattern-Departure trailer, docs/research/no-fake-other-modules.md is unchanged, and internal/testkit/shuttlefake/usagelimit.go still holds UsageLimitEngine and UsageLimitSignalEngine, which gatefixer's TestAwait rows run on. Neither choice of the fix was taken."
  - id: F15
    status: open
    answer: "The asked change landed: finishUsageLimitWait ends or appends the wait, on disk and, after a failed write, in run.state. Both send-path rows pin it. The interval still drops when a later record write succeeds after the failed end write, because updateRelaunchRecord replaces run.state with the disk record. Carried at the same severity."
findings:
  - id: F16
    carries: F14
    severity: BLOCKING
    class: design
    location: internal/testkit/shuttlefake/usagelimit.go#UsageLimitEngine
    summary: "The diff still adds stand-ins for claudeengine, against PATTERN-test-stand-ins (\"No change adds a stand-in this rule forbids\"), and no Pattern-Departure trailer or inventory row names them. shuttlefake.UsageLimitEngine and UsageLimitSignalEngine script claudeengine's usage-limit reading, activity reading, session signals and a false account switch with hand-written answers (the line \"usage-limit\"). gatefixer's usage-limit TestAwait rows run on them. internal/shuttleengine/usagelimitwait_test.go adds three more of the same kind: limitWaitEngine and limitReadingEngine, for claudeengine's usage-limit reading and switch, and stopReed, for reedengine's status. The inventory gives shuttlefake and shuttleengine's in-package engine fakes the verdict `real`."
    fix: "Choose one. (a) Accept the gap. Keep the five types. In a commit of this range that changes internal/testkit/shuttlefake/usagelimit.go or internal/shuttleengine/usagelimitwait_test.go, add a `Pattern-Departure: PATTERN-test-stand-ins` trailer. It names the five types and the missing usage-limited turn-end recording in claudeengine's corpus. Extend the `shuttlefake` row of the shared-kits table in docs/research/no-fake-other-modules.md to name UsageLimitEngine and UsageLimitSignalEngine. Extend the `fakeEngine` row (line 74) of docs/research/no-fake-other-modules/shuttle-reed.md to name limitWaitEngine and limitReadingEngine, and add stopReed beside it under the `reedengine` verdict `real`. The sweep that removes those fakes then removes these too. (b) Build what is missing. Record a usage-limited turn end with its transcript as a claudeengine corpus case through a tier3 contract test, which is the operator's call. Then drive the usage-limit rows of gatefixer's TestAwait, and of shuttleengine's usage-limit tests from an external shuttleengine_test package, through the real claudeengine.Claude over that recording with an account file whose row is fixed. Delete the five types after that. Unverified: whether claudeengine.Claude can be built from gatefixer's tests with an account file whose fixed row makes SwitchAccount answer false. Neither its constructor nor its account geometry was read."
  - id: F17
    carries: F15
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/usagelimitwait.go#finishUsageLimitWait
    summary: "After a failed end write, finishUsageLimitWait keeps the ended wait only in run.state.UsageLimitWaits. Every later write through updateRelaunchRecord (stop.go:75-96) that succeeds replaces run.state with the record read from disk, which lacks that wait. That covers the next limit's beginUsageLimitWait once the directory is writable again, and a relaunch mark. observePause (wait.go:514-525) then excludes less than deadlineExcluded holds, and run.deadline moves back by the whole first wait. The run can end OutcomeTimeout soon after its second re-send. On the load path endLoadLimitWait has added the wait to deadlineExcluded, so the first observePause after the drop does the same. No row pins a successful write after a failed end write."
    fix: "Keep every ended wait the record did not take on the Run itself, so no reload of run.state can drop it. Add a field to Run in internal/shuttleengine/run.go, beside usageWait: `unrecordedUsageWaits []UsageLimitWait`, guarded by run.recordMu. In finishUsageLimitWait's failure branch in internal/shuttleengine/usagelimitwait.go, also append `ended` there. In observePause (internal/shuttleengine/wait.go), under run.recordMu, append the interval of each entry for which run.state.usageLimitWaitAt(entry.Offset) is not found or not Ended. Use the same check the pending wait already gets. In beginUsageLimitWait's and finishUsageLimitWait's updateRelaunchRecord closures, fold each such entry into rs.UsageLimitWaits through endOrAppendUsageLimitWait. Clear the field once a write succeeds, so the next good write carries the waits to disk. Add a row to TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut in internal/shuttleengine/usagelimitwait_test.go. Its directory is read-only through the first wait's end and made writable by a step before the second limit, with reacts {\"START\", usageLimitLine} then finished. The output is written by a step late enough that the two-minute deadline decides the run unless both waits count. Assert OutcomeDone and two waits recorded, both ended. Unverified: the sleep numbers at which the steps must fire, since skipClock's tick count through two waits was not traced, and that the row fails once the observePause change is reverted."
---

### [BLOCKING] New stand-ins for claudeengine and reedengine, with no departure trailer or inventory row

**Location:** `internal/testkit/shuttlefake/usagelimit.go#UsageLimitEngine`, with `limitWaitEngine`, `limitReadingEngine` and `stopReed` in `internal/shuttleengine/usagelimitwait_test.go`.

**Issue:** This carries F14.
`git log 6702002d6..HEAD` shows no `Pattern-Departure:` trailer on any commit, and `docs/research/no-fake-other-modules.md` is not in the diff.
`usagelimit.go` still holds both engines.
Their answers are hand-written: the line `usage-limit`, an `EventStop` with that line as its Raw, a `TurnEndActivity` marking it a usage limit, and a `SwitchAccount` that answers false.
In production claudeengine fills those answers, and PATTERN-test-stand-ins says a fake of a seam another module fills simulates that module.
The gatefixer rows `UsageLimitedTurnEndTheRunnerHoldsIsRunning`, `UnendedUsageLimitWaitCounts…`, `APIErrorTurnEndSignalOfAUsageLimitIsHeld` and `TurnStartAfterTheLimitedTurnEndHoldsNothing` run on them.
The same pattern repeats in the in-package shuttleengine tests, which the inventory (`shuttle-reed.md`, the `fakeEngine` row) also marks `real`.
`limitWaitEngine` scripts the usage-limit line, the reset and the switch answer.
`limitReadingEngine` hides the switch.
`stopReed` scripts reedengine's status after a removal.
I file this as one finding about the method, not one per type.

### [MEDIUM] A later successful record write drops the wait the failed end write kept in memory

**Location:** `internal/shuttleengine/usagelimitwait.go#finishUsageLimitWait`

**Issue:** This carries F15.
The round's fix makes `finishUsageLimitWait` end or append the wait in the record.
After a failed write it does the same to `run.state` under `recordMu`.
So the case F15 named holds now on both paths:
- `AWaitTheRecordNeverTookStillCountsForTheRunsDeadlineOnceItEnds` pins both writes failing.
- `AWaitTheRecordNeverTookIsRecordedEndedWhenALaterWriteSucceeds` pins a failed begin write followed by a good end write.

`updateRelaunchRecord` still reads the disk record when it finds one and sets `run.state = rs` before it applies its change (`stop.go:79-90`).
So the in-memory-only ended wait lasts only until the next successful write.
One such write is the second limit's `beginUsageLimitWait` once the directory is writable again.
Another is a relaunch's `RelaunchingAt` mark.
After it, `observePause` builds `waits` from `run.state` plus the pending `usageWait` only, and the first wait is in neither.
`excluded - run.deadlineExcluded` goes negative by the first wait's length, and `run.deadline` moves back by it.
On the load path the result is the same.
`endLoadLimitWait` already added the wait to `deadlineExcluded`, so Wait's first `observePause` after the drop pulls the deadline back.
The focus asks whether the ended interval stays so that the deadline never moves back on either path.
It stays only until another write succeeds.

## Focus departures

- "does the diff still add a stand-in … and where a stand-in remains, do the commit's Pattern-Departure trailer and the shuttlefake row of docs/research/no-fake-other-modules.md name it?"
  I followed this entry and widened it.
  The same rule applies to the new in-package `limitWaitEngine`, `limitReadingEngine` and `stopReed` in `usagelimitwait_test.go`, a file this round changed.
  So F16 names them too, and its fix names the shuttle inventory row that covers them.
- "a row with a failing record write pin it?"
  Both send-path rows exist and pin the case F15 named.
  The load path has no failing-write row.
  It needs no separate one, since its failure handling is the same `finishUsageLimitWait` code, and its `deadlineExcluded` bookkeeping matches what `observePause` later computes.
  The residual gap is the one F17 names.
