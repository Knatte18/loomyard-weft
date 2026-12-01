---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatefixer/await_test.go#seedUsageLimitWait
    summary: "The new gatefixer tests break PATTERN-test-stand-ins. `seedUsageLimitWait` hand-edits shuttleengine's run.json to add `usageLimitWaits`, and the new `holdingStarter` type scripts `shuttleengine.Runner.HoldAtUsageLimit`, the seam production fills with the runner. Nothing pins that the production Starter has the `UsageLimitHolder` capability, so a changed method signature would silently turn the hold off."
    fix: "Delete `seedUsageLimitWait` (await_test.go) and `holdingStarter` (fixture_test.go). Give `recordingStarter` a `HoldAtUsageLimit(guid string, turnEnd shuttleengine.Event) (bool, error)` method that passes the call to its inner runner, as its `Start` does. Drive the TestAwait rows `TurnEndAHolderHoldsIsRunning`, `TurnEndAHolderDoesNotHoldIsAsking`, `UsageLimitWaitCoveringThePastTimeoutKeepsFixerRunning` and `TimeoutPastTheUsageLimitWaitIsDeadOnIt` through that real runner: write a usage-limited turn-end line to the fixer's events file and let `Runner.HoldAtUsageLimit` record the wait through shuttleengine's own writer. Advance `deps.Clock` past the timeout. Provoke `FailedHoldCountsAsNotHeld` in the real runner, for example through a strand guid with no run record. Add `var _ UsageLimitHolder = (*shuttleengine.Runner)(nil)` to `internal/gatefixer/spawn.go`. Unverified: whether the fixture's engine (a `shuttlefake` engine) implements `UsageLimitReader`, `ActivityReader` and `AccountSwitcher` with a false answer. If it does not, the rows need that engine capability added in `internal/testkit/shuttlefake`, or they move to `internal/shuttleengine`'s own tests with gatefixer keeping only the pass-through."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/websterengine/planfixer.go:217
    summary: "The fix-plan and fix-verify fixer awaits build `gatefixer.Deps` without a `Starter` (planfixer.go:217, verifyfixer.go:265). `holdAtUsageLimit` therefore holds nothing for them. A usage-limited fixer there is still classified `DeadReasonAsking` at once and records no wait, against the added entry that has gatefixer.Await call HoldAtUsageLimit before classifying a fixer dead."
    fix: "In `FixPlanAwait` (internal/websterengine/planfixer.go:217) and `FixVerifyAwait` (internal/websterengine/verifyfixer.go:265), add `Starter: deps.Starter` to the `gatefixer.Deps` literal, as `FixVerifySpawnOrAttach` already does at verifyfixer.go:229. Unverified: that `FixPlanDeps` has a `Starter` field, and that the starter webstercli wires into both deps is the shuttle runner (`webstercli/fixplan.go:25`, `fixverify.go:34` pass `c.starter`; its type was not read). If it is not, pass the runner through a field that carries `gatefixer.UsageLimitHolder`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/wait.go:366
    summary: "When one read holds a usage-limited turn end and a turn start after it, `endUsageLimitWaitAtTurnStart` runs before the wait exists. The `limitWaits` case then begins a wait that no later tick ends, since `turnStartRead` is false from then on. The run waits up to seven days, re-sends the resume line into a session that already went on, and extends its own and every caller's deadline for that whole span."
    fix: "In the `case action == limitWaits:` branch of Wait (internal/shuttleengine/wait.go:366-370), call `run.endUsageLimitWaitAtTurnStart()` when `run.turnStartRead` is true, so the wait just begun ends at once with no send. Keep the `beginHeldWait` call for the false case. Add a row to `TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut` whose seeded events hold the limit line followed by `START` and that asserts nothing is typed and the one recorded wait is ended."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/usagelimitwait.go#beginUsageLimitWait
    summary: "A failed record write puts memory and disk out of step. `updateRelaunchRecord` restores `run.state` on error, and `observePause` reads the waits only from `run.state`. So when `beginUsageLimitWait` cannot write, the run's own deadline misses the wait and the run ends OutcomeTimeout during it, against the comment's claim that only callers' deadlines miss it. When `finishUsageLimitWait` cannot write, the wait stays unended with End at the reset, so deadlines keep moving and a later Wait restores it and re-sends."
    fix: "In internal/shuttleengine/usagelimitwait.go, make `observePause` (wait.go:514-517) take the in-memory wait into account whatever the record holds. Build the interval list from `run.state.UsageLimitWaits`, and add `run.usageWait`'s span when no recorded wait has its Offset. In `finishUsageLimitWait`, apply `endUsageLimitWait` to `run.state.UsageLimitWaits` under `run.recordMu` when the record write fails, so the in-memory copy shows the wait ended. Reword `beginUsageLimitWait`'s doc to state what then holds: the run's own deadline still counts the wait, and callers that read the record miss it."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatefixer/strand.go#newestTurnEnd
    summary: "The `SessionSignalParser` branch of `newestTurnEnd` has no test row. That is the branch through which a Claude usage limit, an API-error turn end, reaches `HoldAtUsageLimit`. `appendTurnEnd` drives only the ParseEvents path (await_test.go:20-31), so dropping `SessionSignalAPIErrorTurnEnd` from its switch, or mis-handling a newer turn start, fails no test."
    fix: "Add rows to `TestAwait` (internal/gatefixer/await_test.go) over an engine that parses session signals. One row's newest signal is an API-error turn end, and the fixer is held. In another, a turn start follows the limited turn end, and the hold is not asked. Build them on the real runner path F1 sets up, not a new stand-in. Unverified: which `shuttlefake` engine in `internal/testkit/shuttlefake` parses session signals."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/accountrelaunch_test.go:770
    summary: "The load-path wait has no row for the run's deadline passing during it, a stop during it, or a turn start ending it. The one load row runs with `Timeout: time.Hour` (accountrelaunch_test.go:720), longer than its 30-minute wait, so neither the deadline move in `endLoadLimitWait` nor the per-poll liveness read during the wait is pinned."
    fix: "Add rows to `TestStart_UsageLimitedLoadTurnRepeatsTheLaunch` (internal/shuttleengine/accountrelaunch_test.go) with a false switch answer. In one, the spec's Timeout is shorter than `UsageLimitFallback` and the start must still return the run with the load typed again. In one, the strand stops during the wait and the start ends died with no load re-typed. In one, a turn start is appended during the wait and the load is not typed again. Unverified: whether `startRelaunchRow` can take a timeout and a mid-wait step without new harness fields; add them to the row struct if not."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/usagelimitwait.go#HoldAtUsageLimit
    summary: "After a re-send that went out, `HoldAtUsageLimit` returns `(true, err)` when the end-of-wait record write fails. `gatefixer.holdAtUsageLimit` (await.go:145-150) discards held on any error, so Await judges the just-resent turn end as asking and ends the fixer."
    fix: "In `Runner.HoldAtUsageLimit`, when `updateUsageLimitWaits` fails after the send, log it at Warn and return `true, nil`. The fixer stays held and the next call finds the wait unended and past its end. Update the doc line that says a failed switch alone returns its error. Unverified: that a re-send repeated on that next call is acceptable. If it is not, keep an in-process note of the sent offset on the Runner."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/usagelimitwait.go#usageLimitIntervals
    summary: "`RunState.UsageLimitWaitWithin` and `Runner.UsageLimitWaitWithin` say a wait still running counts up to `to`, but an unended wait's interval ends at its stored End, the capped reset. A wait still holding past End, while a re-send keeps failing or a fixer stays held after its reset, stops counting, and the run's and callers' deadlines can pass while it holds."
    fix: "In `usageLimitIntervals` (internal/shuttleengine/usagelimitwait.go), give an unended wait the interval end `time.Time` far in the future, or take a `to` argument and use it, so `pauserecord.Excluded` clips it at the window's end. Keep End as the reset for `advanceUsageLimitWait` and `HoldAtUsageLimit`. Add an assertion to `TestRunner_HoldAtUsageLimit_ReSendsOnceAtTheCappedReset` or a row of `TestRunner_HoldAtUsageLimit` reading the wait past End while the send fails."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/usagelimitwait_test.go#TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut
    summary: "Several shuttleengine branches the diff adds have no row. In `advanceUsageLimitWait`: a pause holding the re-send, and a failed re-send tried again on a later tick. In `switchAccountAtLimit`: clearing an API-error watch that already read the turn end. In `Runner.HoldAtUsageLimit`: a turn-end line the events file lacks, an engine with no account switch, and a failed send retried on the next call."
    fix: "Add rows to `TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut` for a pause covering the run at the reset (nothing typed until it lifts), a reed send failing once at the reset (typed on a later tick), and a limit line read by the API-error watch a tick before the hold (no API-error re-send, one resume). Add rows to `TestRunner_HoldAtUsageLimit` for a turn end whose Raw the events file lacks, an engine without `AccountSwitcher`, and a send that fails once."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/tackler_test.go#TestTacklerCall_Rerun
    summary: "Two changed tackler behaviours have no row. On re-entry, `extendDeadline` now also moves the deadline out by paused time. An unreadable pause record now counts as none and still extends by the usage-limit wait, where it used to stop the extension. No Rerun row sets `f.paused`, and the fixture's `PausedWithin` never errors (tackler_test.go:189)."
    fix: "Add two rows to `TestTacklerCall_Rerun` (internal/sheddriver/tackler_test.go). One has a marker past its deadline and `f.paused` long enough to move the deadline past now, and expects an attach for the remainder. The other has a `PausedWithin` that errors and a long `f.fake.usageWait`, and expects an attach extended by the wait alone. Add a fixture field for the pause error if none exists."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/hold.go:101
    summary: "The `AccountSwitcher` doc says that without the capability a usage limit is handled by waiting it out. After this diff the wait is the uncounted wait that only a false switch answer starts. An engine without the capability gets the API-error re-send (`switchAccountAtLimit` returns `limitUnhandled`), and `HoldAtUsageLimit` holds nothing for it."
    fix: "In internal/shuttleengine/hold.go:101, replace the line with one saying that without the capability a usage-limited turn end is handled as any other API error, re-sent and counted."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md:47
    summary: "The unbounded-wait list says the load turn's hold wakes once per back-off, from 30 seconds doubling to five minutes. During a usage-limit wait of up to seven days, `loadSkillTurn` now sleeps at most one poll interval and reads reed's status each time (loadturn.go:220-227), with no back-off."
    fix: "In pattern/PATTERN-daemon-wakeups.md, extend the `internal/shuttleengine/loadturn.go` bullet: while the load waits out a usage limit it wakes every `pollInterval`, floored at one second, to read reed's status until the limit's capped reset. Name the usage-limit wait of shuttle's Wait in the same list if the list's shuttle `Wait` entry does not already cover it."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section's blast radius `shuttle` names less than the diff can break. The diff changes the deadlines of the shed tackler, the arbiter, dobby's describe and tidy strands and every gate fixer, so a wrong change breaks agent runs across shed, dobby and the gates, not shuttle alone."
    fix: "In _lym/landing/summary.md, set the `**Blast radius:**` line to `agents`."
---

### [BLOCKING] The gatefixer tests hand-write shuttleengine's record and script its runner

**Location:** `internal/gatefixer/await_test.go#seedUsageLimitWait`, `internal/gatefixer/fixture_test.go#holdingStarter`

**Issue:** PATTERN-test-stand-ins says a test edits no byte of another module's record. It also says a fake for a seam that another module fills in production simulates that module, and that no change adds such a stand-in.
`seedUsageLimitWait` unmarshals, edits and rewrites `run.json`, a record that shuttleengine alone writes.
`holdingStarter` is a new type that answers `HoldAtUsageLimit` with scripted values in place of `*shuttleengine.Runner`.
The standing-fake inventory lists only `recordingStarter`, as a pass-through to the real runner (`docs/research/no-fake-other-modules/webster-shed.md:132`).
Production reaches the hold only through a type assertion on the Starter, and no compile-time check or test pins that the runner satisfies it.

### [MEDIUM] Webster's fix-plan and fix-verify fixers never reach the hold

**Location:** `internal/websterengine/planfixer.go:217`, `internal/websterengine/verifyfixer.go:265`

**Issue:** Both awaits pass `gatefixer.Deps` with no `Starter`, so `holdAtUsageLimit` returns at its type assertion.
A usage-limited webster fixer is classified dead as asking on its first poll, and no wait is recorded to extend its timeout.
The added entry asks `gatefixer.Await` to hold a usage-limited fixer before classifying it dead.

### [MEDIUM] A wait begun with a turn start in the same read never ends early

**Location:** `internal/shuttleengine/wait.go:366`

**Issue:** `endUsageLimitWaitAtTurnStart` runs at `wait.go:334`, before the held branch creates the wait.
The `limitWaits` case then begins the wait even though `run.turnStartRead` is true.
Later ticks read no new turn start, so the wait lasts until its reset and then types the resume line into a session that went on long before.

### [MEDIUM] A failed record write leaves the in-memory and recorded waits out of step

**Location:** `internal/shuttleengine/usagelimitwait.go#beginUsageLimitWait`, `#finishUsageLimitWait`

**Issue:** `updateRelaunchRecord` restores `run.state` on a failed write (`stop.go:92-94`).
`observePause` reads the waits only from `run.state` (`wait.go:514-517`).
So a failed begin write leaves the run's own deadline counting the wait, and the run can time out during it; `beginUsageLimitWait`'s doc says only callers miss it.
A failed finish write keeps the wait unended at its reset, both in memory and on disk.

### [MEDIUM] newestTurnEnd's session-signal branch is untested

**Location:** `internal/gatefixer/strand.go#newestTurnEnd`

**Issue:** Every new TestAwait row uses `appendTurnEnd`, which drives the ParseEvents branch alone.
The session-signal branch, which carries a Claude API-error turn end to the hold, has no row that fails when it breaks.

### [MEDIUM] The load-path wait lacks deadline, stop and turn-start rows

**Location:** `internal/shuttleengine/accountrelaunch_test.go:770`

**Issue:** The only load row runs with a one-hour timeout over a 30-minute wait.
So the deadline move in `endLoadLimitWait` and the liveness read every poll during the wait are unpinned.
So is the turn start that ends the wait without a retype.
The acceptance criteria ask that a run whose deadline passes during the wait does not end, and that a stop during it ends the run.

### [LOW] HoldAtUsageLimit's error after a sent re-send ends the fixer

**Location:** `internal/shuttleengine/usagelimitwait.go#HoldAtUsageLimit`

**Issue:** It returns `true` with an error when only the end-of-wait write failed.
`gatefixer.holdAtUsageLimit` turns any error into not held, so the fixer is judged asking right after its turn was re-sent.

### [LOW] An unended wait counts only up to its reset, not up to the window's end

**Location:** `internal/shuttleengine/usagelimitwait.go#usageLimitIntervals`

**Issue:** The interval of an unended wait ends at End, the capped reset, so `pauserecord.Excluded` stops counting it there.
Both `UsageLimitWaitWithin` docs say a running wait counts up to `to`.
A wait held past its reset, while a re-send fails or a fixer stays held, then counts toward every deadline.

### [LOW] Several new shuttleengine branches have no row

**Location:** `internal/shuttleengine/usagelimitwait_test.go#TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut`

**Issue:** No row covers these branches:
- the pause hold of the re-send, and its retry after a failed send;
- the API-watch correction in `switchAccountAtLimit`;
- `HoldAtUsageLimit`'s missing-line, no-switcher and failed-send paths.

### [LOW] The tackler's re-entry pause extension and unreadable-pause change are untested

**Location:** `internal/sheddriver/tackler_test.go#TestTacklerCall_Rerun`

**Issue:** `extendDeadline` now runs on re-entry with paused time included.
It also extends by the wait when the pause record is unreadable.
No row sets paused time on re-entry or makes `PausedWithin` fail.

### [LOW] AccountSwitcher's doc still says an engine without it waits

**Location:** `internal/shuttleengine/hold.go:101`

**Issue:** The doc says an engine without the capability waits out the limit.
In fact only a false answer from a switcher starts the wait.
Without a switcher, the turn end goes to the API-error re-send.

### [LOW] The daemon-wakeups list misdescribes the load hold's wake during a usage-limit wait

**Location:** `pattern/PATTERN-daemon-wakeups.md:47`

**Issue:** The list gives the load hold a back-off from 30 seconds to five minutes.
During a usage-limit wait it now wakes every poll interval for up to seven days.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The diff moves the deadlines of the tackler, the arbiter, dobby's describe and tidy agents and the gate fixers.
A wrong change breaks those agent runs, not shuttle alone.

## Rejected

- code-correctness F6, the tackler summing paused time and the usage-limit wait: the answer key's Exports fixes the recorded wait as a duration read beside the pause record's paused time. A plain sum is the shape it asks for. An overlap only lengthens the tackler's deadline, and the focus's double-count concern is about waits overlapping each other, which `pauserecord.Excluded` unions.
- code-scope F2, that a pause does not end the wait: the record's "a stop or pause of the run still ends it" says the run still answers a stop or pause during the wait, not that a pause should cut the wait short. The diff defers the re-send under a covering pause, the deadline excludes paused time, and `Runner.Send` refuses a send into a paused target (`send.go:127`), which `HoldAtUsageLimit` retries on the next call.
- code-tests finding 2, no check that the production Starter has the capability: folded into F1, whose fix adds the compile-time assertion.
