```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's changes to the goal points of the board entry under `## Goal`. The record holds no `Added after Discussion` entries.

**Goal points (Delivers and Exports)**
- G1: D5's declared-wait readers, which are the wait-reminder row, Beam-Await, the raddle split approval in interactive mode, the plan-ahead parked mark and runfsm's Parked state.
- G2: D6 whole, the idle stall.
- G3: D7 whole, the gate and verify stalls, run before the notice and replacing it under true or full.
- G4: D8 whole, the row-overrun bound through a beamcli seam over `reportengine.ComputeTiming`. It covers the medians in the state record, the constants, the floor and the fallback.
- G5: D1's stall records for the three kinds under true and full.
- G6: D9's chase lines with the action text and awake-time intervals, D7's severe post under full one `beam.halt_chase_min` interval after its chase, and D6 and D8 never posted.
- G7: the tier0 tests that the D6, D7 and D8 criteria name.
- G8: the exports, the timing-medians seam and the declared-wait reading.

**Per change**
- C1, `battencli.DeclaredWait` and `TestDeclaredWait` (`internal/battencli/dobbynotice.go`): G1 and G8.
- C2, `battencli.VerifyRunning` and `TestVerifyRunning`: G3, the verify marker reader.
- C3, the child recipe read into the new `ChildReading.Recipe` (`dobbynotice.go`, `runnotice.go`): G4, since the recipe picks the bound.
- C4, the beamcli `severeDeps` wiring (`AwaitRows`, `DeclaredWait`, `VerifyMarker`, `TimingMedians`, `RowPhase`) and `timingMedians` (`internal/beamcli/dobbydeps.go`): G1, G3, G4 and G8. G4 asks for this seam to be wired in beamcli.
- C5, `reportcli.ComputeTiming` pulled out of the `report timing` verb (`internal/reportcli/timing.go`): forced by C4. The seam needs the same computation with live pairs and machine sleeps, and the verb's behaviour is unchanged.
- C6, `childRowPhase` exported as `reportengine.RowPhase` (`internal/reportengine/timingspans.go`): forced by C4 and G4. The bound needs the phase that holds the current row, and the timing report has no per-row median.
- C7, `runstall.go`:
  - `declaredWait`: G1.
  - The idle stall in `readRunningStalls`: G2.
  - `readStallHolds`, `readGateStalls` and `readVerifyStall`: G3.
  - `overrunBound`, `timingMedians` and the constants: G4.
  - `slowKind`: G6.
  - `RowSight`: G4.
- C8, `severe.go`:
  - The new stall kinds and `StallState` keys: G5.
  - The ways-forward constants and the `chaseLine` cases: G6.
  - The `stallPostLine` gate and verify cases: G6, D7's severe post.
  - The `slowKind` check in `chaseStall`: G6, D6 and D8 never posted.
  - The new `SevereDeps` seams: G8.
  - `stallTick`, the `severeRun` wiring and `Row` in `holdSevere` and `sameSevere`: G2, G3 and G4.
- C9, `stopstall.go`: `stallElapsed` gives the new kinds awake time (G6), and `chaseDue` chases gate and verify stalls at once (G3).
- C10, `gatehold.go`:
  - `chasedHold` skipping the notice: G3.
  - `holdsByKey` extracted: forced by C7, which shares it.
  - `gateHoldLine` split into `gateHoldFacts`: forced by G3, since the chase carries the notice's facts.
- C11, the `loop.go` fields `quietRuns`, `medians` and `mediansTried`: G2 and G4.
- C12, `runnotice.go` keeping the quiet runs for the same tick: G2.
- C13, `state.go` `TimingMedians`: G4.
- C14, the comments in `config.go`, `doc.go` and `template.yaml`: forced by G2, G3 and G4. The meanings of `beam.gate_hold_factor`, `beam.gate_hold_min` and `beam.halt_chase_min` they describe now carry new uses.
- C15, the tests:
  - `runstall_test.go`: G7.
  - The `wireGateHolds` refactor in `gatehold_test.go`: forced by C15's gate harness.
  - The `DeclaredWait` stub in `severe_test.go`: forced by C7. The idle stall now opens in that scenario after the hour of pause.

**Per goal point**
- G1: C1, C4, C7.
  The runfsm Parked branch exists in `declaredWait`, `internal/dobbyengine/runstall.go` diff line 378.
- G2: C7, C8, C11, C12.
- G3: C2, C4, C7, C8, C9, C10.
- G4: C3, C4, C5, C6, C7, C11, C13.
- G5: C8, since `severeHalts` calls `severeRun` when `level.On()` is true, under true and full alike.
- G6: C7, C8, C9.
  I could not compare the action text with D9's action bullets: the Sketch's D9 text was not in any source I could reach.
- G7: C1, C2, C15.
- G8: C1, C4, C8.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it.

The `reportcli` and `reportengine` edits fall outside the three packages in the record's `## Scope` section. That section is the writer's claim, not the measuring stick, and G4 names `reportengine.ComputeTiming`, so these edits are licensed. The `timingMediansRetry` throttle and the rule to compute only after the 60-minute floor are implementation choices inside G4. They are not new scope.

Tool calls: none. I created no throwaway repository.
