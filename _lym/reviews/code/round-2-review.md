---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/dobbyengine/runstall_test.go#newStallHarness
    summary: newStallHarness still fills Severe.DeclaredWait, Severe.VerifyMarker, Severe.TimingMedians and Severe.RowPhase with hand-written fakes. In production battencli.DeclaredWait, battencli.VerifyRunning, beamcli's timingMedians over reportcli.ComputeTiming, and reportengine.RowPhase fill them, so each fake is a stand-in for another module that PATTERN-test-stand-ins forbids a change to add. Only the severe_test.go DeclaredWait fake is gone.
    fix: "No route the code offers today satisfies the rule, so the fix is one of two choices. (a) Build the missing seam: export a daemon test kit from internal/dobbyengine under internal/testkit (the harness clock, passHarness and the severe fakes are unexported _test.go code today), then move every row of TestSevereHalts_IdleStall, TestSevereHalts_GateAndVerifyStalls and TestSevereHalts_RowOverrunStall that needs a declared wait, a running verify, phase medians or a row phase into an internal/beamcli test that builds the deps through severeDeps over a real task worktree, with landed runs seeded through hubforge and a hermetic machine-sleep read; in internal/dobbyengine keep only rows whose four seams stay nil (no wait, no verify stall, the 180-minute fallback). Unverified: whether hubforge can seed landed archive runs that reportengine.ComputeTiming counts per recipe, and whether reportcli.ComputeTiming's journalctl spawn can be kept out of a tier0 test. (b) Accept the gap: leave the fakes and have the run's record carry the parent's acceptance of these four stand-ins, since PATTERN-test-stand-ins otherwise forbids them."
  - id: F2
    carries: F2
    severity: BLOCKING
    class: design
    location: internal/battencli/dobbynotice_test.go#writeRecord
    summary: TestVerifyRunning still writes verifytree's marker as raw YAML through writeRecord. The marker is verifytree's record, and PATTERN-test-stand-ins requires it to be written by verifytree's own writer. The plan-ahead record and raddle state now go through loomshed's writers, and the empty approval file is presence-only, so both of those are settled.
    fix: "verifytree's only marker writer, writeMarker in internal/verifytree/marker.go, is unexported, and verifytree.Verify spawns the verify command, so no tier0 battencli test reaches the real writer today. Choose one. (a) Build the route: move the marker-state rows (running, waiting, paused, a gone PID) into a verifytree test in package verifytree, where writeMarker is reachable, and keep in TestVerifyRunning only the absent-worktree and no-marker rows plus one running row whose marker a tier1 test produces by driving verifytree.Verify with a command that blocks until the test has read it; then remove writeRecord, keeping the approval file's empty write as an os.WriteFile in TestDeclaredWait. Unverified: whether a tier1 battencli test may spawn the verify command under PATTERN-test-speed. (b) Accept the gap: leave the raw marker and have the run's record carry the parent's acceptance of this stand-in."
  - id: F3
    carries: F9
    severity: LOW
    class: design
    location: internal/beamcli/dobbydeps.go#timingMedians
    summary: No test checks that timingMedians converts reportengine's TimingReport.Phases into the dobby's medians, a nil Seconds read as zero and Runs carried over, nor that a cancelled context fails the computation. The ChildReading.Recipe half of the prior finding is now pinned in TestReadNoticeChild.
    fix: "This coverage rests on the same missing route as F1: a beamcli test needs a hub with landed runs that reportengine.ComputeTiming reads, seeded through hubforge, and a hermetic machine-sleep read. Choose one. (a) With F1's route built, add to the internal/beamcli test F1 creates a row that seeds landed runs of one recipe and asserts the medians map timingMedians returns, including a phase whose Seconds is nil, and a row with a cancelled ctx that wants an error. Unverified: whether hubforge can seed such runs. (b) Accept the gap with F1's acceptance."
prior:
  - id: F1
    status: open
    answer: The fixer deferred to the parent, and no added entry settles it; carried as F1.
  - id: F2
    status: open
    answer: The plan-ahead record, raddle state and approval file are settled; the raw verify marker remains, carried as F2.
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: open
    answer: The recipe half is fixed; the timingMedians conversion half is untested, carried as F3.
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [BLOCKING] The stall tests still fake four seams other modules fill

**Location:** `internal/dobbyengine/runstall_test.go#newStallHarness`

**Issue:** Focus question 1, verdict: yes, the fakes remain.
`newStallHarness` assigns `h.d.deps.Severe.DeclaredWait`, `VerifyMarker`, `TimingMedians` and `RowPhase` to closures over `stallFake`.
In `internal/beamcli/dobbydeps.go` `severeDeps` fills the same four from `battencli.DeclaredWait`, `battencli.VerifyRunning`, `timingMedians` (over `reportcli.ComputeTiming`) and `reportengine.RowPhase`.
PATTERN-test-stand-ins says a seam the module under test declares does not make its fake the module's own when another module fills it, and that no change adds such a stand-in.
The `severe_test.go` row now sets `RunNotices.Quiet = 0` instead of faking `DeclaredWait`, which settles that half.
The fixer's report names why the rest could not move: the daemon harness is unexported test code, and the medians need seeded landed runs and a hermetic sleep read.
I found nothing in the code that gives a route around that, so the fix offers the two choices.

### [BLOCKING] TestVerifyRunning hand-writes verifytree's marker

**Location:** `internal/battencli/dobbynotice_test.go#writeRecord`

**Issue:** Focus question 2, verdict: the plan-ahead record now goes through `loomshed.UpdatePlanAhead` and the raddle state through `loomshed.UpdateRaddleState`.
The approval file is written empty, and `DeclaredWait` only stats it, so it is a file whose presence alone counts and no stand-in.
The verify marker is still a raw YAML string built by the `marker` closure and written by `writeRecord`.
`verifytree`'s only writer, `writeMarker`, is unexported, and the rule sends a test that cannot drive the real module into that module.

### [LOW] timingMedians' conversion of the timing report is untested

**Location:** `internal/beamcli/dobbydeps.go#timingMedians`

**Issue:** TestReadNoticeChild now writes the child recipe through `shedrun.WriteChildRecipe` and asserts `child.Recipe`.
No test runs `timingMedians`, so its mapping of `TimingReport.Phases` (nil `Seconds` to zero, `Runs` carried) and its post-call `ctx.Err()` check go unchecked; the route it needs is F1's.

## Focus verdicts not raised as findings

- Focus question 3, kept stalls after a failed read: `readRunningStalls` now returns the unread kinds, and `severeRun` skips their stalls with `continue`.
  The kept stall comes from `liftStall(recorded)` with its `ChasedAt`, and once the read works `add` takes the recorded stall again, so no second chase follows.
  A failed `TaskWorktree` read in `readGateStalls` calls `keep(stallKindGate)`.
  Each failed child, pause, driver, agents or agent-end read in `runNotice` and `noticeCondition` sets `unreadQuiet`, so the idle stall is kept.
  Rows `AFailedAgentsReadDoesNotMakeTheEpisodeChasedTwice`, `AFailedHoldersReadChasesNothingUntilItReadsAgain` and `AFailedWorktreeReadDoesNotMakeTheHoldChasedTwice` pin this.
  One gap is left: when `runNotices` cannot read the state record it returns with both maps freshly emptied, so a recorded idle stall is dropped if `severeHalts`' own state read then succeeds.
  The same key would then reopen unchased.
  Both reads hit the same file within one tick, so this needs a transient failure between them; in an incremental round it is below the BLOCKING bar for a new finding.
- Focus question 4, awake time: dropping `tick.sleeps` from the gate or verify `AwakeSince`, or `tick.sleeps` or `paused` from the row's, fails respectively `AMachineSleepInsideAGateHoldDoesNotCount` (a chase at 53 wall minutes), `AMachineSleepInsideAVerifyDoesNotCount` (a chase at 30 wall minutes), `AMachineSleepIsNotTimeAtTheRow` and `APauseIsNotTimeAtTheRow` (a chase before their `requireChases(t, s, 0)`).
- Focus question 5, the stop context: `SevereDeps.TimingMedians` takes `ctx`, threaded from `severeHalts` through `severeRun`, `readRunningStalls`, `overrunBound` and the daemon's `timingMedians`.
  `reportcli.ComputeTiming` passes it to `exec.CommandContext` for journalctl.
  `reportengine.ComputeTiming(sources, options)` takes no context, so a stop does not interrupt the archive read itself; `timingMedians` only discards the result after it.
  Prior F10's fix asked for the threading to `reportcli.ComputeTiming`, which landed, so F10 is resolved, and the archive read's latency is left to the summary's hand check of the first computation's duration.
