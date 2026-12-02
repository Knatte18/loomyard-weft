```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I name the test that pins it, or none.

**Behaviour → pinning test**

- Idle stall opens after the quiet window and is chased `beam.halt_chase_min` later, not before → `TestSevereHalts_IdleStall/OpensAfterTheQuietWindowAndIsChasedAnIntervalLater`
- Idle stall: a sleep inside either span does not count → `.../AMachineSleepInsideEitherSpanDoesNotCount`
- Idle stall under full is chased and never posted → `.../UnderFullItIsChasedAndNeverPosted`
- Idle stall held off by a park mark, the raddle approval, Beam-Await, a wait-reminder row or a live wait → the matching `.../...HoldsItOff` and `AWaitLiveSendsNone` rows. The park mark and the raddle approval go through the same fake `DeclaredWait`.
- A zero quiet window sends no idle stall → `.../AZeroQuietWindowSendsNone`
- runfsm Parked as a declared wait (`declaredWait` Parked branch) → none. The branch cannot be reached, because `severeHalts` does not call `severeRun` for a parked run.
- Gate stall: a hold within its bound (52m) is not chased, one past it is chased, and a restart sends no repeat → `TestSevereHalts_GateAndVerifyStalls/AHoldPastItsBoundUnderTrueSendsOneLineTheChase`
- Chase replaces the notice under true (one line) → same row (`wantNotices` 0)
- Notice under false / under a pause / on a failed send → `UnderFalseTheNoticeGoesAndNoChase`, `AChaseHeldByAPauseLeavesTheNotice`, `AFailedChaseSendLeavesTheNotice`
- Factor 0: no gate stall, verify stall still opens (29m not chased, 30m chased) → `FactorZeroOpensNoGateStallAndStillTheVerifyStall`
- A verify waiting for a slot is not chased → `AVerifyThatWaitsForASlotIsNotChased`
- Gate chase line carries the notice's facts → `TheGateChaseNamesTheHoldAsTheNoticeDoes`
- Gate stall posted under full one interval after its chase → `UnderFullTheGateStallIsPostedOneIntervalAfterItsChase`
- Verify stall's severe post line (`stallPostLine` verify case) → none
- Verify chase line body and idle chase line body (detail text) → none. The tests assert only the key and the way-forward suffix.
- Gate and verify stalls measured on awake time (sleeps subtracted in `readGateStalls` and `readVerifyStall`) → none
- Gate stall only for holds under the run's task worktree (`underWorktree` filter in `readGateStalls`) → none
- Under full, `ErrNoOrchStrand` counts as chased and skips the notice → none
- Row bound of 3× median, the 60m floor, the 180m fallback (thin phase, no phases, row with no phase, failed first computation) → `TestSevereHalts_RowOverrunStall/Bounds/*`
- Row clock starts at the child status's write time → `Bounds` (the expected line names `since t0`)
- Declared waits not chased, and no medians computed while waiting → `DeclaredWaitsAreNotChased/*`
- Medians computed only once a row has stood 60m, kept in the state record, reused after a restart, recomputed at 6h → `KeptMediansAreReusedAfterARestartUntilSixHoursOld`
- A failed computation keeps the previous medians, with the 30m retry gap → `AFailedComputationKeepsThePreviousMedians`
- Overrun never posted under full → none. The harness default is `AutonomyOn` (severe_test.go:58), so the "want none" Slack assertion in `Bounds` never exercises `slowKind` in `chaseStall`.
- Row overrun measured less sleeps and pauses → none
- Row sight kept across a pause (`holdSevere`) and across a restart (persisted `Severe.Row`, `sameSevere` row compare) → none
- A failed read keeps the recorded stalls of its kinds (declared-wait read → idle and overrun; holders read → gate; verify-marker read → verify) → none
- `battencli.DeclaredWait` → `TestDeclaredWait/*`. The `raddle.Session == 0` guard and a corrupt record returning an error have no row.
- `battencli.VerifyRunning` → `TestVerifyRunning/*`. An absent task worktree has no row.
- `readNoticeChild` reads `ChildReading.Recipe` from the child-recipe record → none (no Recipe assertion in dobbynotice_test.go)
- `beamcli.timingMedians` conversion (nil `Seconds` → 0, `Runs` carried) → none
- `reportcli.ComputeTiming` extraction and the `RowPhase` rename → existing `TestTimingSleepNote` (cli_test.go:94) and `TestComputeTiming` (timing_test.go:360). Behaviour is unchanged.
- `stallElapsed` and `chaseDue` rewrites for the three existing kinds → the existing severe_test stall-chase rows. Gate and verify use `chaseDue` 0, pinned by the gate rows above.
- gatehold_test.go refactor (`wireGateHolds`) → no assertion removed or widened. severe_test.go:491 change adds only a `DeclaredWait` seam and loosens nothing.

**Findings**

1. MEDIUM, design. `internal/dobbyengine/runstall.go` `readRunningStalls` / `readGateStalls` / `readVerifyStall`: awake-time measurement of the row-overrun stall (sleeps and paused intervals) and of the gate and verify stalls (sleeps) has no test row. Removing `tick.sleeps`/`paused` from any of the three `AwakeSince` calls passes every test. D7 and D8 say these stalls are measured less sleep (and, for D8, pauses). Evidence: runstall_test.go:355–492 and 204–353 hold no `clock.suspend` or pause; `suspend` appears only in the idle rows, runstall_test.go:103 and 107.
2. MEDIUM, design. `internal/dobbyengine/runstall.go` `readRunningStalls` (`keep` on a failed `declaredWait`, holders or verify read): a failed read keeping the recorded stalls of its kinds has no test row. The change description claims this behaviour as a design decision. Evidence: runstall_test.go wires `DeclaredWait` and `VerifyMarker` with nil errors only (lines 47–48). gatehold_test.go:204's `holdersErr` drives only the notice.
3. MEDIUM, design. `internal/dobbyengine/severe.go` `chaseStall` (`slowKind` guard): "an overrun is never posted" is asserted only under `AutonomyOn`, where nothing is ever posted. Removing `slowKind(stall.Kind)` from the guard leaves the overrun rows passing. Evidence: runstall_test.go:401 runs under the harness default `AutonomyOn` (severe_test.go:58). Only the idle row sets `AutonomyFull` (runstall_test.go:123).
4. LOW, design. `internal/dobbyengine/severe.go` `holdSevere` (`Row: memory.Row`) and `sameSevere` (row compare): the row sight surviving a pause and a restart has no row. `KeptMediansAreReusedAfterARestartUntilSixHoursOld` moves the child to a new history length right after `restartDobby` (runstall_test.go:456–457), so the persisted sight is never read back.
5. LOW, design. `internal/dobbyengine/severe.go` `chaseLine` idle and verify cases, and `stallPostLine` verify case: the detail text of these lines has no test. The idle and gate rows check only the key and the way-forward suffix (runstall_test.go:192–196, 313–317). No verify-stall row runs under full.
6. LOW, design. `internal/dobbyengine/runstall.go` `readGateStalls` (`underWorktree` filter): no row puts a hold under another worktree, so a gate stall opened for another run's hold would pass. Evidence: `wireGateHolds` holds only `/hub/task/sub` (gatehold_test.go:191).
7. LOW, design. `internal/battencli/dobbynotice.go` `readNoticeChild` (`child.Recipe`) and `internal/beamcli/dobbydeps.go` `timingMedians`: the recipe read from the child-recipe record, and the nil-`Seconds` conversion into `PhaseMediansReading`, have no test. Evidence: no `Recipe` in dobbynotice_test.go, and no test file under internal names `timingMedians`.
8. NIT, design. `internal/battencli/dobbynotice.go` `DeclaredWait` (`raddle.Session == 0` guard) and `VerifyRunning` (absent task worktree): neither branch has a row in `TestDeclaredWait` or `TestVerifyRunning` (dobbynotice_test.go:167–176, 225–229).

Tool calls:
1. grep of test files for the medians seam, the holder-error fake, `RowPhase`/`ComputeTiming` tests and suspend/pause use: the manifest did not cover the existing test files.
2. grep of severe_test.go for the harness's default level and of dobbynotice_test.go for a Recipe assertion: needed to judge findings 3 and 7.

I created no throwaway repository.
