```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. Trace each change in the diff to the goal point it builds, and each goal point to its changes.

**Decisions.** The answer key is a decision record alone. Its `## Goal` holds the points below, and the record has no `Added after Discussion` entries.
- **G1:** once the farm move lands, read the package's counts again.
- **G2:** cut tests that repeat coverage by merging them, dropping them or moving them to a later tier, as PATTERN-test-speed asks.
- **G3:** the sleep goes first. A test that waits on a timer waits on the event instead.
- **G4:** state the aim and the result in git calls, processes and sleep seconds, never in wall seconds.
- **G5:** no test is replaced by a recording, snapshot or replay (PATTERN-test-stand-ins).

**Changes → goal point**
- **C1:** the event-wait helpers in `test_integration_test.go`. These are `awaitChange`, `watchNearest`, `eventuallyAt` and the constants `eventualBound` and `fileWaitBackstop`. → G3.
- **C2:** the detached-run waits move to `eventuallyAt`: `waitPhaseOf`, `currentRunIn`, `runnerPIDOf`, `waitExitOf`, `readPIDFile`, and the line-file waits of steps 6 and 7. → G3.
- **C3:** the farm waits move to `awaitChange`. These are `waitFarmStatus`, which takes paths and `farmStatusBound`; `awaitListenerState`, `awaitState` and `awaitProvisioned`; `awaitFile`; and the pid file in farmlink. → G3.
  - The edits to `waitFarmStatus`'s callers in farm, farmrun and pair, and the switch to `rig.awaitIdleFarm` in farmmodules, are forced by the signature change in C3.
- **C4:** the five dropped flow steps. → G2.
  - The removal of `abandonGrace`, `requireFailedStart`, the `none` launch mode, `helperRoleEnded` and `runnerNeverStartedLine` is forced by C4.
  - So are the edits to the file header in `detachfront_integration_test.go` and to the doc of `TestGateTest_DotnetBuildStep`.
- **C5:** the new doc line on `eventually`, which says it suits a state no file change shows. → forced by C1 and C3, since it tells which helper to use where.
- Every change traces. No change is unrequested scope.

**Goal point → changes**
- **G1:** no change in the diff. It is a measurement, reported in the change description.
- **G2:** C4. Nothing is merged or moved to a later tier.
- **G3:** C1, C2 and C3, partly. Finding 2 covers the gap.
- **G4:** no change in the diff. The change description's table states the result in git calls, processes and sleep seconds, and gives no wall seconds.
- **G5:** met. The diff adds no recording or replay.

**Findings**

1. **MEDIUM**, class `scope`. Location: `internal/gatecli/scopes_integration_test.go:814-845`, where the `TestGateTest_DotnetBuildStep` step "a dotnet scope that selected no test class runs the build once in tier0's slots…" was dropped. G2 allows a drop only where coverage repeats, and this step's coverage does not repeat elsewhere.
   - The step was the only live test of a dotnet scope that selects no test class. In that case the shared build runs alone, a build-only run, in a slot of tier0's pool, and no tier0 command runs.
   - The covering tests the commit and the change description name do not drive that path:
     - The LiveFlowsOverOneHub shared-build step (`test_integration_test.go:1071-1110`) runs a Go-scoper call over `./pkg` with test targets, so no scope with no test class is reached.
     - The `TestPlanTierRuns` dotnet row (`tiers_test.go:429-440`) only plans `tier0 computed none buildonly`, at tier0, and runs nothing.
   - The steps that remain in `TestGateTest_DotnetBuildStep` (`scopes_integration_test.go:821-845`) cover an empty or inert diff, which runs no build, and a carry: false whole command. The dotnet no-test-class step at `scopes_integration_test.go:718-722` sets no shared build.
   - The executed build-only run in a slot, with its exit failing the call, is now untested live.
   - Fix: restore the step, or move its assertions into an existing dotnet shared-build step.

2. **MEDIUM**, class `scope`. G3 is only partly built: several waits on a file still poll `eventually` on a 10 ms timer, though a file event shows each change.
   - `test_integration_test.go:505` (`standIn`, which waits on the stand-in's record file)
   - `test_integration_test.go:1331` (the gate's wait record under `f.waitDir`)
   - `detachfront_integration_test.go:570` (the key's current-run file changing)
   - `farm_integration_linux_test.go:300` (the server's log file contents)
   - `farmrun_integration_linux_test.go:759` (the pair output log)
   - `farmrun_integration_linux_test.go:1120` (a run directory's removal)

   The new doc on `eventually` (`test_integration_test.go:561`) says it suits a state no file change shows, which these callers contradict. The change description says `eventually` stays for such waits.
   - Fix: move these waits to `eventuallyAt` or `awaitChange` on the file or directory each one reads.

**Tool calls**
- Read `scopes_integration_test.go:700-812`, to check whether a remaining dotnet step drives the build-only run with no test class. My context held only grep hits for that file.
- Read `scopes_integration_test.go:814-880`, to see the steps left in `TestGateTest_DotnetBuildStep` after the drop. The diff showed only the removed hunk.

I created no throwaway repository.
