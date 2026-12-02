---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/dobbyengine/runstall_test.go#newStallHarness
    summary: "The new dobbyengine tests fill the DeclaredWait, VerifyMarker, TimingMedians and RowPhase seams with hand-written fakes, and severe_test.go adds one more DeclaredWait fake. In production battencli, reportcli and reportengine fill these seams, and PATTERN-test-stand-ins says no change adds such a stand-in."
    fix: "Drive the real readers. Move each row that needs a declared wait, a running verify or phase medians out of internal/dobbyengine/runstall_test.go into a test in internal/beamcli. There, build the dobby's deps through severeDeps, so that battencli.DeclaredWait, battencli.VerifyRunning, timingMedians and reportengine.RowPhase run for real. Build the task worktree's records through their owners' writers (see F2), and build the landed runs through hubforge. In internal/dobbyengine keep only rows whose seams are left nil: a nil DeclaredWait reads no wait, a nil VerifyMarker reads no verify stall, and a nil TimingMedians or RowPhase gives every row the 180-minute fallback. Also keep rows that use only dobbyengine's own seams. In internal/dobbyengine/severe_test.go, in the AQuestionAskedUnderAPauseCountsTheIntervalFromTheLift row, replace the DeclaredWait fake by setting h.d.deps.RunNotices.Quiet = 0, so no idle stall opens. Unverified: whether hubforge can seed landed archive runs that reportengine.ComputeTiming reads as landed runs of a recipe. If it cannot, no real route exists for the TimingMedians rows, and that must be raised for the parent to rule. Also unverified: whether the question row asserts anything that Quiet = 0 changes."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/dobbynotice_test.go#writeRecord
    summary: "TestDeclaredWait and TestVerifyRunning hand-write loomshed's plan-ahead record and raddle state, the raddle approval file and verifytree's marker as raw JSON or YAML. PATTERN-test-stand-ins requires another module's record to be written by that module's own writer."
    fix: "Write the plan-ahead record with loomshed.UpdatePlanAhead(loomengine.PlanAheadRecordPath(taskLocation), loomengine.PlanAheadRecordLockPath(taskLocation), ...), setting Parked, or leaving it empty for the no-park row. Write the raddle state with loomshed.UpdateRaddleState(loomengine.RaddleStatePath(taskLocation), loomengine.RaddleStateLockPath(taskLocation), ...), setting Mode, Session, ProposedSession and Approval. Write the approval file through the production function that writes loomengine.RaddleApproval. Unverified: which function that is; find it with a grep for RaddleApproval(. verifytree has no exported marker writer (writeMarker is unexported). So produce the running marker by driving verifytree's real Verify with a command that blocks until the test has read it, or move the marker-state rows into a verifytree test where writeMarker is reachable. Unverified: whether Verify can be driven from a tier0 battencli test. Then remove writeRecord."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runstall.go#readRunningStalls
    summary: "A stall kept after a failed declared-wait, holders or verify-marker read has an empty detail, since detail is never stored, yet severeRun still chases it. The orch gets a line such as 'idle since , its driver alive', while the log says no chase goes."
    fix: "Have readRunningStalls also return the stall kinds whose read failed this tick: idle and overrun after a failed declaredWait, gate after a failed Holders read, and verify after a failed VerifyMarker read. In severeRun's chase loop, skip a stall of those kinds with continue, as unasked already skips question stalls, so a kept stall is neither chased nor posted until its read works again. Add a row, in the package F1 places the stall tests in, where the read fails after an idle stall opened: no chase goes that tick, and the stall is chased once the read works again."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/dobbyengine/runstall.go#readGateStalls
    summary: "A failed task-worktree read in readGateStalls drops the recorded gate stalls, and so does a failed child or agents read in runNotice, which leaves no quiet finding, for the idle stall. Neither is kept. On the next tick the same key opens as a new stall that has not been chased, so one hold or idle episode is chased twice."
    fix: "In readGateStalls, take the keep function as readVerifyStall does, and call keep(stallKindGate) when GateHolds.TaskWorktree fails. For the idle stall, add a per-tick set of slugs to the daemon beside quietRuns, reset with it in runNotices. Fill it in runNotice and noticeCondition where noticeFailures.Fail records a failed child or agents read and returns with no finding. In readRunningStalls, call keep(stallKindIdle) for a slug in that set instead of dropping its idle stall. Add rows in which the worktree read or the agents read fails for one tick after the stall's chase, and assert that no second chase follows."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/runstall_test.go#TestSevereHalts_GateAndVerifyStalls
    summary: "No test row checks that the gate and verify stalls count awake time, or that the row-overrun stall leaves out sleeps and pauses. Dropping tick.sleeps or paused from the three AwakeSince calls in runstall.go passes every test."
    fix: "Add rows in the package F1 places the stall tests in. First, a gate hold whose 53 minutes of wall time hold a 10-minute h.clock.suspend is not chased; it is chased once 52.5 awake minutes have passed. Second, a running verify with a suspend inside its 30 minutes is not chased at 30 wall minutes. Third, an overrun row with a suspend, and one with a covering pause that is later lifted, is not chased at the wall-clock bound."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/runstall_test.go#TestSevereHalts_RowOverrunStall
    summary: "The 'an overrun is never posted' assertion in the Bounds rows runs under the harness default, AutonomyOn, where nothing is posted. Dropping stallKindOverrun from slowKind leaves every row passing."
    fix: "In at least one Bounds row, set s.level = AutonomyFull before the probes. Its len(s.slack) == 0 assertion then exercises the slowKind guard in chaseStall for an overrun stall."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/runstall_test.go#TestSevereHalts_RowOverrunStall
    summary: "No row checks that the row sight survives a pause (holdSevere keeps Row) or a dobby restart (Severe.Row is persisted, and sameSevere compares it)."
    fix: "Add a row whose child has a zero Modified, so a lost sight would restart the clock at now. Probe 40 minutes, then restartDobby, then probe until the bound without changing CurrentProducer or HistoryLen, and assert the chase comes at the original bound. Add a second row with a covering pause in the middle of the span."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/runstall_test.go#TestSevereHalts_GateAndVerifyStalls
    summary: "No row puts a gate hold under another run's worktree, so dropping the underWorktree filter in readGateStalls would chase a hold that belongs to another run, and every test would still pass."
    fix: "Add a row in which the gate fake's holder has Worktree /hub/other/sub, past its bound, and assert that the run task gets no gate chase."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbynotice_test.go
    summary: "No test checks that readNoticeChild fills ChildReading.Recipe from the child-recipe record, or that beamcli's timingMedians converts the timing report, with a nil Seconds read as zero and Runs carried over."
    fix: "In the battencli test of the run notices' child reading, write the record with shedrun.WriteChildRecipe(prime, slug, \"darn\") and assert child.Recipe == \"darn\". Cover timingMedians in the beamcli tests that F1 adds, over a hub whose landed runs it builds."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbydeps.go#timingMedians
    summary: "The TimingMedians seam takes no context, so timingMedians runs reportcli.ComputeTiming with context.Background(). When the dobby stops, it cannot cancel the whole-archive read or the journalctl spawn that runs inside the probe tick."
    fix: "Change SevereDeps.TimingMedians to func(ctx context.Context, since time.Time) and thread severeHalts' ctx through severeRun, readRunningStalls, overrunBound and the daemon's timingMedians to the seam. In internal/beamcli/dobbydeps.go, pass that ctx to timingMedians and on to reportcli.ComputeTiming."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbynotice_test.go#TestDeclaredWait
    summary: "TestDeclaredWait has no row for the raddle.Session == 0 guard, and TestVerifyRunning has no row for an absent task worktree."
    fix: "Add a TestDeclaredWait row at Raddle-Write in interactive mode with session 0 and proposed session 0 that wants false. Add a TestVerifyRunning row that asks for a slug with no task worktree and wants none running with no error."
---

## Review

The diff builds what the amended entry asks for: D6's idle stall, D7's gate and verify stalls replacing the gate-hold notice under true and full, D8's row-overrun bound through the beamcli seam, and the declared-wait readers.
Two BLOCKING findings come from PATTERN-test-stand-ins, a listed constraint: the new tests fake seams and records that other modules own.
The MEDIUM findings are two failure paths that make a chase wrong (an empty line, or a second chase) and an awake-time behaviour no test pins.

Focus verdicts:

- D6: the idle stall opens on the tick the quiet condition holds, with Since at that tick, and is chased once `beam.halt_chase_min` of awake time has passed. `judgeAgents` removes sleeps and pauses from the quiet window, and `stallElapsed` removes sleeps from the chase interval. A pause holds the stall and restarts its interval from the lift. A zero quiet window gives no quiet finding, so no stall opens. Correct, apart from F4.
- D7: in `loop.go` the tick runs `severeHalts` before `gateHolds`, `chaseDue` is 0 for gate and verify, and `chasedHold` skips the notice only when the stall's chase was sent. Under false no stall is recorded, so the notice goes. A pause or a failed send leaves ChasedAt zero, so the notice goes. A factor of 0 makes `readStallHolds` read no holds, while `readVerifyStall` still applies `beam.gate_hold_min` from the marker's Started. Correct.
- D8: factor 3, the 60-minute floor, 5 sample runs, the 180-minute fallback, the 30-day window and the 6-hour age are named constants. `overrunBound` falls back for a row no phase holds and for a recipe outside `runRecipes`, since `RowPhase` finds no table. It also falls back for a thin phase. The medians are kept in `State.TimingMedians` and kept when a computation fails. The seam is wired in beamcli, and dobbyengine imports no reportengine. Correct.
- The declared-wait readers in battencli match the Goal's list. The verify marker is read through `verifytree.ReadMarker`, and only its running state counts.
- D9 precedence: the Goal gives this entry only the chase lines, the awake-time intervals and D7's severe post. Precedence belongs to the sibling entry `chase-precedence-ladder`, so its absence here is no finding. The existing halt, driver and question kinds keep wall time, and the arbiter and unsettled kinds keep awake time. I could not check the action text of the chase lines against D9's action bullets: no source I could reach holds the Sketch's D9 text.
- Test literals: the bound rows assert 90, 60 and 180 minutes, and the gate line is a literal, so none recomputes the code's formula. The gatehold_test.go change only moves the harness wiring into a function and loosens no assertion.
- Scope: the reportcli extraction and the `RowPhase` export are forced by the D8 seam the Goal names. The doc.go, config.go and template.yaml edits describe the new uses of the keys.

### [BLOCKING] New dobbyengine tests fake seams that other modules fill

**Location:** internal/dobbyengine/runstall_test.go#newStallHarness
**Issue:** `newStallHarness` fills DeclaredWait, VerifyMarker, TimingMedians and RowPhase by hand. In production, `severeDeps` fills them from battencli, reportcli and reportengine. The RowPhase fake invents a phase table. `severe_test.go` adds one more DeclaredWait fake. PATTERN-test-stand-ins: "An interface the module under test declares does not make its fake the module's own" and "No change adds a stand-in this rule forbids."

### [BLOCKING] battencli tests hand-write loomshed and verifytree records

**Location:** internal/battencli/dobbynotice_test.go#writeRecord
**Issue:** The plan-ahead record, the raddle state, the approval file and the verify marker are written as raw bytes. The rule requires each to be written by its owning module's writer, and a test may edit no byte of one.

### [MEDIUM] A stall kept after a failed read is chased with an empty line

**Location:** internal/dobbyengine/runstall.go#readRunningStalls
**Issue:** `keep` re-adds recorded stalls whose unexported detail was never stored, and `chaseStall` chases a stall that has not yet been chased. The orch then gets a chase line with a blank detail, while the failure log says no chase goes.

### [MEDIUM] A failed worktree or agents read drops a stall, so the same episode is chased twice

**Location:** internal/dobbyengine/runstall.go#readGateStalls
**Issue:** When `TaskWorktree` fails, `readGateStalls` returns without keeping the recorded gate stalls. When the child or agents read fails, `runNotice` records no quiet finding, and the idle stall is not kept either. On the next good tick, `add` finds no record under the same key, so it opens a fresh stall that has not been chased. The gate stall is chased again at once. The idle stall is chased again one `beam.halt_chase_min` later. The summary's claim that a failed read keeps its kinds' stalls does not cover these two reads.

### [MEDIUM] No test pins awake time for the gate, verify and overrun stalls

**Location:** internal/dobbyengine/runstall_test.go#TestSevereHalts_GateAndVerifyStalls
**Issue:** Only the idle rows use `clock.suspend`. D7 and D8 measure these stalls less sleep, and D8 also less pauses, yet removing the intervals from `AwakeSince` passes every test.

### [LOW] An overrun's never-posted rule runs only under AutonomyOn

**Location:** internal/dobbyengine/runstall_test.go#TestSevereHalts_RowOverrunStall
**Issue:** The no-Slack assertion holds under AutonomyOn whatever `slowKind` says.

### [LOW] No row checks that the row sight survives a pause or a restart

**Location:** internal/dobbyengine/runstall_test.go#TestSevereHalts_RowOverrunStall
**Issue:** The restart row moves the child to a new history length right after the restart, so the persisted sight is never read back.

### [LOW] No row checks the task-worktree filter of the gate stall

**Location:** internal/dobbyengine/runstall_test.go#TestSevereHalts_GateAndVerifyStalls
**Issue:** Every fake hold sits under the run's own worktree.

### [LOW] No test checks the child recipe read or the medians conversion

**Location:** internal/battencli/dobbynotice_test.go
**Issue:** `ChildReading.Recipe` and beamcli's `timingMedians` mapping decide the row bound, and no test asserts either.

### [LOW] The timing computation cannot be cancelled

**Location:** internal/beamcli/dobbydeps.go#timingMedians
**Issue:** The seam carries no context, so a dobby stop waits out a whole-archive read and the journalctl spawn.

### [NIT] Two reader branches have no row

**Location:** internal/battencli/dobbynotice_test.go#TestDeclaredWait
**Issue:** The `Session == 0` guard and `VerifyRunning`'s absent-worktree case have no row.

## Rejected

- code-tests 5 (no test of the detail text in the idle and verify lines): only the orch reads these lines; no code parses them. The testing rules give no layout test to such output.
- code-correctness 2 (under full, a missing orch strand also skips the gate-hold notice): the notice posts through the same `orchcli.NotifyRunFrom` wrapped in `requirePosted` (`internal/beamcli/dobbydeps.go` 603–606). With no orch strand it would not reach anyone either, and the change description states this choice.
- code-correctness 3 (the unreachable `runfsm.Parked` branch in `declaredWait`): the Goal names runfsm's Parked state among the declared-wait readers. Its Exports name the declared-wait reading every chase kind can call, so the branch serves the export as well as today's caller.
- code-affected-set's note on `contracts/orchrole/role-autonomy.md`: the sibling entry `chase-precedence-ladder` delivers that Chases section.
