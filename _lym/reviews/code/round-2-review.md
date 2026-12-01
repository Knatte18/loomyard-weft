---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "seedUsageLimitWait and holdingStarter are gone; recordingStarter passes HoldAtUsageLimit to the real *shuttleengine.Runner, the rows write a usage-limit line to the events file and let the runner record the wait, FailedHoldCountsAsNotHeld removes run.json (a removal the stand-in rule allows), and spawn.go pins var _ UsageLimitHolder = (*shuttleengine.Runner)(nil). The new shuttlefake engines the rows run on are raised separately as F14."
  - id: F2
    status: resolved
    answer: "FixPlanAwait and FixVerifyAwait now pass Starter: deps.Starter; webstercli's setRunner sets c.starter = runner, the *shuttleengine.Runner, so the type assertion to UsageLimitHolder holds in production."
  - id: F3
    status: withdrawn
    answer: "Rebuttal accepted. pollEventsTick sets turnStartRead from a turn start past held.offset; it stays true through the tick, and advanceUsageLimitWait at wait.go:439 calls endUsageLimitWaitAtTurnStart after the limitWaits case began the wait. Row ATurnStartReadInTheBatchOfTheLimitEndsTheWaitAtOnceWithNoReSend pins it."
  - id: F4
    status: open
    answer: "Half fixed. observePause now counts the in-memory wait while it runs, and a failed end write ends it in run.state. A failed begin write still loses the wait once it ends, because finishUsageLimitWait only ends a wait the record already holds. Carried as F15."
  - id: F5
    status: resolved
    answer: "Rows APIErrorTurnEndSignalOfAUsageLimitIsHeld and TurnStartAfterTheLimitedTurnEndHoldsNothing run newestTurnEnd's SessionSignalParser branch over UsageLimitSignalEngine."
  - id: F6
    status: resolved
    answer: "TestStart_UsageLimitedLoadTurnRepeatsTheLaunch gains AWaitLongerThanTheRunsTimeoutDoesNotEndTheStart, AStrandThatEndsDuringTheWaitLeavesTheStartWithNoLoadTypedAgain and ATurnStartDuringTheWaitEndsItAndTheLoadIsNotTypedAgain."
  - id: F7
    status: resolved
    answer: "HoldAtUsageLimit logs a failed end-of-wait write at Warn and returns true, nil; the doc's last line states it."
  - id: F8
    status: resolved
    answer: "An unended wait's interval now ends at usageLimitWaitOpenEnd, so pauserecord.Excluded clips it at the window's end; TestRunner_HoldAtUsageLimit_ASendThatFailsIsTriedAgainOnTheNextCall asserts 20 minutes past a 10-minute reset."
  - id: F9
    status: resolved
    answer: "The pause, refused-send and API-error-watch rows are in TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut; the missing-line and no-switch rows are in TestRunner_HoldAtUsageLimit; the failed send has its own test."
  - id: F10
    status: resolved
    answer: "TestTacklerCall_Rerun gains a paused-time row with no marker and a row whose PausedWithin errors and whose deadline still moves out by the usage-limit wait; the fixture has pausedErr."
  - id: F11
    status: resolved
    answer: "hold.go now says a usage-limited turn end is handled as any other API error, re-sent and counted, without the capability."
  - id: F12
    status: resolved
    answer: "PATTERN-daemon-wakeups' loadturn bullet now names the per-pollInterval wake during a usage-limit wait up to seven days."
  - id: F13
    status: resolved
    answer: "summary.md's Blast radius line reads agents."
findings:
  - id: F14
    severity: BLOCKING
    class: decision
    location: internal/testkit/shuttlefake/usagelimit.go#UsageLimitEngine
    summary: "The diff adds two new stand-ins for a repository module, against PATTERN-test-stand-ins (\"No change adds a stand-in this rule forbids\"). UsageLimitEngine and UsageLimitSignalEngine stand in for claudeengine's usage-limit reading, activity reading, session signals and account switch, with hand-written answers (the line \"usage-limit\", a false switch). gatefixer's TestAwait rows run on them. The inventory gives shuttlefake the verdict `real`. claudeengine's corpus holds no usage-limit recording, so these rows cannot drive the real engine yet."
    fix: "Choose one. (a) Accept the gap: keep UsageLimitEngine and UsageLimitSignalEngine in internal/testkit/shuttlefake/usagelimit.go. Add a Pattern-Departure trailer naming PATTERN-test-stand-ins and the missing usage-limit recording to the commit that changes this file. Add a row for the two engines to the shuttlefake row of docs/research/no-fake-other-modules.md, so the sweep that removes shuttlefake removes them too. (b) Build what is missing: record a usage-limited turn end with its transcript as a claudeengine corpus case through a tier3 contract test (the operator's call). Then drive gatefixer's usage-limit TestAwait rows through the real claudeengine.Claude over that recording, an account file whose row is fixed, and the shuttlefake reed, and delete usagelimit.go. Unverified: whether a claudeengine.Claude can be built from gatefixer's tests with an account file whose fixed row makes SwitchAccount answer false. Neither its constructor nor its account geometry was read."
  - id: F15
    severity: MEDIUM
    class: design
    carries: F4
    location: internal/shuttleengine/usagelimitwait.go#finishUsageLimitWait
    summary: "When beginUsageLimitWait cannot write the record, observePause counts run.usageWait only while the wait runs. finishUsageLimitWait then sets run.usageWait to nil. Its update changes nothing: endUsageLimitWait finds no recorded wait at that Offset, and the write succeeds. If the write fails instead, the fallback finds none in run.state either. The next observePause leaves the wait out, so run.deadline moves back by the whole wait (wait.go:523-525). The run then ends OutcomeTimeout at the deadline check right after its re-send. The load path does the same thing once Wait's first observePause runs, because endLoadLimitWait added the wait to deadlineExcluded. beginUsageLimitWait's doc says the run's own deadline still counts the wait, which stops holding once the wait ends."
    fix: "In finishUsageLimitWait (internal/shuttleengine/usagelimitwait.go), build ended := UsageLimitWait{Start: wait.Start, End: now, Offset: wait.Offset, Ended: true}. In the updateRelaunchRecord closure, end the wait when rs.UsageLimitWaits holds one at wait.Offset, and otherwise append ended. On a write error, apply the same end-or-append to run.state.UsageLimitWaits under run.recordMu, replacing the current endUsageLimitWait-only fallback. Recorded and in-memory waits then keep the ended interval, and observePause keeps excluding it. Add a row to TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut. Its run directory is made read-only through permkit.Chmod before the limit is read, so both writes fail. Assert the run ends OutcomeDone after the one re-send, not OutcomeTimeout. Skip the row as TestRun_SwitchAccountAtLimit_ADeclinedRelaunchHandlesTheLimitAsWithoutASwitch does where the directory stays writable. Unverified: that the harness's run directory can be made read-only after newRun without breaking the reads Wait makes first. permkit's API was not read."
---

### [BLOCKING] New shuttlefake engines are stand-ins for claudeengine

**Location:** internal/testkit/shuttlefake/usagelimit.go#UsageLimitEngine

**Issue:** PATTERN-test-stand-ins forbids a test kit from holding a stand-in for a repository module, and says no change adds one.
`UsageLimitEngine` and `UsageLimitSignalEngine` are new in this round.
They implement `UsageLimitReader`, `ActivityReader`, `AccountSwitcher` and `SessionSignalParser` with hand-written answers: the line `usage-limit` reads as a limit, and the switch always answers false.
Production fills those capabilities from `claudeengine`.
`internal/gatefixer`'s usage-limit `TestAwait` rows run on these engines, and gatefixer does not declare the interfaces.
`docs/research/no-fake-other-modules.md` lists `shuttlefake` as replacing `claudeengine` and `codexengine`, with the verdict `real`.
`internal/shuttleengine/claudeengine/testdata/corpus` holds no usage-limit case, so the real engine cannot be driven over a recording yet.
That makes this a choice for the parent: accept the gap and record it, or build the recording first.
The round-1 fix text pointed at `shuttlefake` as one option, so this round is the first chance to flag it.

### [MEDIUM] A wait the record never took drops out of the run's deadline when it ends

**Location:** internal/shuttleengine/usagelimitwait.go#finishUsageLimitWait

**Issue:** Round 1's F4 fix covers a failed write while the wait runs: `observePause` appends `run.usageWait`'s open interval when the record lacks it.
It also covers a failed end write: the fallback ends the wait in `run.state`.
After a failed begin write, `finishUsageLimitWait` clears `run.usageWait`, and neither the record nor `run.state` holds the wait.
The next `observePause` computes `excluded` without it.
Because `run.deadline.Add(excluded - run.deadlineExcluded)` subtracts the drop, the deadline moves back by the whole wait.
Over a wait longer than the spec's timeout, `wait.go:477` then times the run out on the tick after the re-send.
On the load path, `endLoadLimitWait` adds the wait to both `run.deadline` and `run.deadlineExcluded`, so Wait's first `observePause` takes it back off.
No row makes a record write fail during a wait.

## Focus departures

- "Test coverage of the diff's new branches: ..." — this round raises no new non-BLOCKING finding for coverage, under the incremental-round rule. Every branch the directive names now has a row. The one exception is a failed begin write, which F15's fix covers.
