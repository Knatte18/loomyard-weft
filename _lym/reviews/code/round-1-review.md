---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runstall.go:188
    summary: A recorded row-overrun stall, chased or not, is dropped on any probe tick that finds the run at work, so the same overrun-<row>-<len> stall reopens with ChasedAt zero once the work ends and is chased again, a piecer each time under full autonomy.
    fix: "In readRunningStalls, on the branch where d.atWorkRuns[slug] holds and d.unreadQuiet[slug] does not, carry each recorded stall of kind stallKindOverrun whose ChasedAt is set into found through liftStall(stall, now), and append stallKindOverrun to unread so it is not chased that tick; drop a recorded overrun stall not yet chased, so its chase interval counts anew once the work ends, as the package doc says. Say in the readRunningStalls doc and in internal/dobbyengine/doc.go that a chased row-overrun stall is kept while the run is at work. Add a row to TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds, or a sibling subtest in the same test, that lets the stall open and be chased, sets the work, probes past beam.halt_chase_min, ends the work, probes past it again, and asserts the one chase task overrun-Darn-Write-4. Unverified: that this row fails on the current code; it should, since the current code drops the stall on the at-work tick."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runnotice.go:376
    summary: Any busy session counts as work, the background cause included, though the board entry, the diff's own comments and shuttleengine's RunningTurn call only a busy turn mid-turn; a background task that never ends holds the overrun stall off for good.
    fix: "Set stamp.atWork from shuttleengine.SessionState{Name: shuttleengine.SessionStateName(run.SessionState), Cause: run.SessionCause}.RunningTurn() instead of comparing SessionState to SessionBusy alone. Change the AgentRun comment at runnotice.go:59 to say a busy state on a turn holds the row-overrun stall off, and the package doc line in internal/dobbyengine/doc.go to say an agent mid-turn rather than an agent whose session reads busy. Add to the AnAgentMidTurn case, or a row beside it, a run whose SessionState is busy with SessionCause background, which must not hold the stall off."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/battencli/wire.go:616
    summary: The at-work finding takes the whole of waitLive, which also holds a parent-lock wait, a child at an operator-waiting row and any unheld shuttle wait marker, wider than the board entry's live gate process of the run; a run stuck in such a wait now opens neither the idle nor the row-overrun stall.
    fix: "Give the RunNoticeDeps.Agents seam (internal/dobbyengine/runnotice.go:129) a further result, workLive, true only for a live verify that is not paused or for gateProcessLive, the registered gate runner or cold fixer, and set it in readAgentActivity (internal/battencli/wire.go:616) beside the existing early returns, which keep setting waitLive as now. Pass it to judgeAgents and set activityStamp.atWork from workLive in place of waitLive; leave the quiet notice reading waitLive. Update noticeFake in internal/dobbyengine/runnotice_test.go and the ALiveGateProcess case to set the new field. Unverified: whether an operator-waiting row is already a declared wait through WaitReminders.Rows or KnockOff.AwaitRows; if every such row is, dropping it from the at-work finding changes nothing for it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/runstall_test.go:623
    summary: AnUnreadableAgentRead fails the read before any overrun stall is recorded, so no test pins the documented keep of an already recorded, possibly chased, row-overrun stall on a failed read; a broken keep would chase the same stall twice.
    fix: "Add a case to TestKnockOffs_RowOverrunStall, beside WorkUnderWayHoldsItOffUntilTheWorkEnds, modelled on TestKnockOffs_IdleStall/AFailedAgentsReadDoesNotMakeTheEpisodeChasedTwice: newOverrunHarness, probe a minute, probe past the 90-minute bound and then past beam.halt_chase_min so the stall is chased once, set f.agentsErr, probe once, clear it, probe twice past beam.halt_chase_min, and assert chaseKeys(s.orch) equals the one task overrun-Darn-Write-4. Unverified: that the case fails once keep(stallKindOverrun) at runstall.go:189 is removed."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runnotice.go:308
    summary: On a dead driver, or one inside driverStartGrace, noticeCondition returns before reading the agents and the wait, so atWork is false and unreadQuiet unset, and the row-overrun stall opens while a gate process of the run may still be live.
    fix: "In noticeCondition, on the !alive returns, record the slug in a new daemon set, such as unjudgedWork, reset in runNotices beside atWorkRuns; in readRunningStalls treat a slug in that set as d.unreadQuiet is treated for the overrun branch alone, keeping the recorded overrun stall and opening none. Leave the idle branch as it is."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/runnotice.go:402
    summary: The logSessionStatesAtNotice doc still says no notice, stamp or finding depends on the state fields, while activityStamp.atWork now reads SessionState.
    fix: "Change the third line of the logSessionStatesAtNotice doc to say no notice depends on the state fields, and drop the stamp and finding from it, since the at-work part of the stamp now reads the session state."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/wire.go:797
    summary: The readSessionStatesByStrand doc says the states are only logged beside run notices, and its Warn says the notice logs carry none, though a failed read now also makes every agent read as not mid-turn for the row-overrun stall.
    fix: "Change the readSessionStatesByStrand doc's second line to say a failed read yields none, so the notice logs carry none and no agent reads as mid-turn for the row-overrun stall; change the Warn text at wire.go:801 to name both effects."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:10
    summary: The change description lists a live wait as a gate runner, a cold fixer, a verify, a parent-lock wait or a waiting row, but readAgentActivity also counts any unheld shuttle wait marker, and it says the keep follows a failed agents read where any failed child, pause, driver, agents or agent-end read keeps the stall.
    fix: "In _lym/landing/summary.md, add an unheld shuttle wait marker to the list of live waits at line 10, or the narrower list F3 leaves, and at line 15 say that a failed read of the child, its pause, its driver or its agents keeps the recorded row-overrun stall and opens none."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/knockoff.go:74
    summary: overrunWayForward tells the chaser to nudge the agent at work, while a row-overrun stall now opens only when no agent is mid-turn and no wait is live.
    fix: "Change overrunWayForward to read \"read the run's agents, nudge the one holding the row through creel, and hold the run with `lym tender pause --hold` when it does not move\"."
---

### [BLOCKING] A chased row-overrun stall is dropped while the run is at work and chased again

**Location:** `internal/dobbyengine/runstall.go:188`

**Issue:** On a probe tick that finds the run at work, `readRunningStalls` neither adds nor keeps the overrun stall, so the recorded one leaves `next.Stalls` with its `ChasedAt`.
On the next tick with no work, `add` finds no recorded stall of key `overrun-<row>-<len>` and opens a fresh one, chased `beam.halt_chase_min` later.
An agent that works in turns between probe ticks flaps between the two, and each flap sends another chase, and under full autonomy another piecer once the last one has ended (`offerPiecer` dedupes only an in-flight piecer, `piecer.go:248`).
Before the change a chased overrun stall stood until the row moved; the change brings back the agent spend the board entry wants gone.

### [MEDIUM] A busy session on background work counts as an agent mid-turn

**Location:** `internal/dobbyengine/runnotice.go:376`

**Issue:** `SessionBusy` also covers a turn that ended with background tasks outstanding (`sessionstate.go:231-233`), which `SessionState.RunningTurn` says is no running turn.
The board entry asks for an agent mid-turn, and the diff's comments at `loop.go` and `runstall.go:135` say mid-turn, while the package doc says busy.
A background task that never ends holds the overrun stall off for good; with a quiet window above zero the idle stall still chases such a run, with `RunNotices.Quiet = 0` nothing does.
A session that died mid-turn on an engine that cannot prove its liveness reads busy on a turn too (`sessionstate.go:295-312`); the fix leaves that gap, which needs a liveness the engine does not give.

### [MEDIUM] The at-work finding takes the whole of waitLive

**Location:** `internal/battencli/wire.go:616`

**Issue:** `readAgentActivity` sets `waitLive` for a live verify, a parent-lock wait, a child at an operator-waiting row, a gate runner or cold fixer, and any unheld shuttle wait marker.
The board entry licenses a live gate process owned by the run; the verify is the gate's own run of the tree.
A parent-lock wait or a wait marker that hangs now gets no idle stall, as before, and no row-overrun stall either.

### [MEDIUM] No test pins keeping a recorded overrun stall on a failed read

**Location:** `internal/dobbyengine/runstall_test.go:623`

**Issue:** The doc at `doc.go` and `runstall.go:140`, and the change description, say a failed read keeps the recorded row-overrun stall.
`AnUnreadableAgentRead` sets the error before the row passes its bound, so `keep(stallKindOverrun)` has nothing to keep, and replacing it with a bare skip leaves the test green.
The idle stall's twin guard has its test, `AFailedAgentsReadDoesNotMakeTheEpisodeChasedTwice`.

### [LOW] A dead driver skips the work read and lets the overrun stall open

**Location:** `internal/dobbyengine/runnotice.go:308`

**Issue:** The driver-dead and grace returns build an empty activity stamp without reading the wait or the sessions, and set no unread mark, so the overrun stall is judged as not at work.
A driver stall or driver-dead notice usually covers it through `coverStall`, which limits the harm.

### [LOW] logSessionStatesAtNotice still calls the state fields shadow logging

**Location:** `internal/dobbyengine/runnotice.go:402`

**Issue:** The comment says no stamp or finding depends on the state fields, which the diff's `atWork` now contradicts.

### [LOW] readSessionStatesByStrand still says the states are only logged

**Location:** `internal/battencli/wire.go:797`

**Issue:** Its doc and Warn text say a failed read costs only the notice logs; it now also clears every agent's mid-turn reading for the row-overrun stall.

### [LOW] The change description's list of live waits and failed reads is incomplete

**Location:** `_lym/landing/summary.md:10`

**Issue:** The list omits the unheld shuttle wait marker that `readAgentActivity` counts (`wire.go:666-674`), and line 15 names only the agents' read, while a failed child, pause, driver or agent-end read sets `unreadQuiet` too.

### [NIT] overrunWayForward points at an agent at work

**Location:** `internal/dobbyengine/knockoff.go:74`

**Issue:** The stall now opens only when no agent is mid-turn, so "the one at work" names a state the stall rules out.

## Notes on the focus

- `noticeCondition` and `judgeAgents`: the pause-covered, child-not-running, driver-dead and grace paths return before an at-work stamp is built; only the driver paths matter, since the others reach no overrun judgement (F5).
- `readRunningStalls`: both maps are filled on probe ticks only, and `knockOffs` runs on the same ticks with the same run filter. A failed state read in `runNotices` leaves them empty, but `knockOffs` reads the same record and then usually fails too, so no finding.
- An already recorded stall on an at-work tick is dropped, which neither the docs nor the board entry ask for (F1).
- Busy and waitLive as signs of work: F2 and F3.
- The new test: each case fails without its change; the unreadable case does not exercise keeping a recorded stall (F4).
- The change description: F8. The two-way door and the one-word blast radius `dobbyengine` hold: the diff changes no record format, config meaning or outward push.
- `lym gate test ./internal/dobbyengine` passed on this tree.
