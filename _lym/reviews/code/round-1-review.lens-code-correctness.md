```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** For each function and branch the diff adds or changes, I ran one concrete case, including the failure paths of the shared-hub mutations.

**Cases run**
- **`flowrig` helpers** (`wireForHub`/`stubInnerRun` with nil and non-nil readStatus, `ensureStatusFile`, `writeBoardBattenCommands`, `plantBattenRun`, `seedCancelRun`/`seedRunRecords`, `assertNoRunWritten`, `pairBranch`, `remoteBranchExists`). They behave as the deleted versions did; `plantBattenRun` now writes a literal JSON equal to the old marshalled status. Correct.
- **`createflow`**
  - The `step` helper stops on the first failed step.
  - In the `RefusedAccountResolution` step, `recorder.refusal` is reset by `t.Cleanup` before Seed-Child re-enters the create. Correct.
  - `ArmFromThePair` removes the fresh stamp and asserts it is written again. Correct.
  - The prefix r4/ carries into the teardown's `RecordsBranchName(branch)` assertion. Correct.
- **`pairflow`**
  - Each step's restore runs on its success path: `.git` and the directory renamed back, origin record rewritten, `ParentWorktree` reset, park cleared, layers and marker removed. On a failure the flow stops. Correct.
  - Command-rows: a failed subtest returns before the restore, then the parent step fails and the flow ends. Correct.
- **`runshedflow`**
  - Clock fixed while running, a minute per pass from paused on.
  - `spawns` is reset before the awaiting check; no old test asserted spawns earlier.
  - Archive paths are read under `anchorRel`. Correct.
- **`teardownflow`**
  - The unreachable-origin halt, then the refused deletion (tag present, remote branch kept), then the resume. Correct.
  - The comment's "either way" does not match what runs (finding 5).
- **`cancelflow`**: the precondition guard on the deleted committed record holds before `FinishesAnUnfinishedRemoval`. Correct.
- **`readoptflow`**: the rows chain re-made pairs; the prefix is seeded back. The transport step restores origin only inside the Sleep seam (finding 2).
- **`catchupflow`**
  - The detached HEAD is re-attached by cleanup; the unreachable records URL is restored by cleanup; the landing entry is cleared by cleanup.
  - The unreachable-prime push step has no cleanup (finding 1).
  - The fsck step leaves the tracking ref deleted (finding 3).
- **`dobbyflow`**
  - Cleanup order is LIFO: locks first, then the park clear, then the forget, then parent locks last. Correct.
  - The view reader leaves its dobby state record behind (finding 4).
- **`passgate`**: row 1's deferred `done()` clears its op before row 2 expects none; the cancelled rows run last. Correct.
- **`beamflow`**
  - The prime's dirt is lifted while the beam pairs are made, then put back.
  - `MarkBeam` is applied before `inner`'s guard step.
  - The planted directory at left's path is removed by subtest cleanup before the ready-flag step.
  - Orch state rows run in order; the notice daemon overwrites the prime state.

  Correct.
- **`wire_seams_test.go`**: `XDG_STATE_HOME` is set beside `HOME`; the test was already serial. Correct.

**Findings**

1. **LOW · design** · `internal/battencli/catchupflow_integration_test.go`, step `An_unreachable_prime_origin_hands_the_prime_to_the_pusher_and_still_pushes_the_pair`
   - The prime's records origin URL is put back only inside `f.onStart`, and only when the prime target starts. No `t.Cleanup` restores it.
   - If the push fails before the prime is handed to the pusher, the shared records remote stays at `http://127.0.0.1:1/x`. The diverged-origin and wired-resume steps then fail for the wrong reason.
   - This flow's `t.Run` calls do not stop on a failed step.
   - Evidence: diff part 6, lines 326–351 (`f.onStart`; the only cleanup resets `f.onStart`).
2. **LOW · design** · `internal/battencli/readoptflow_integration_test.go`, step `AResumeReconcileRetriesATransportFailureAndResumesOnceOriginAnswers`
   - The prime worktree's and the prime records' origin URLs are put back only in the `Sleep` seam.
   - A reconcile that fails without sleeping leaves both at a dead port. Every later row of the shared hub then fails at the wrong step.
   - Evidence: diff part 15, lines 148–166.
3. **LOW · design** · `internal/battencli/catchupflow_integration_test.go`, step `A_fetch_that_fails_locally_with_every_tip_readable…`
   - The step deletes alpha's tracking ref `refs/remotes/origin/<task branch>`, and its cleanup removes only the lock file.
   - Every later push and wired-resume step then runs over a pair with no tracking ref, a state no old test had.
   - Evidence: diff part 6, lines 231–241.
4. **LOW · consistency** · `internal/battencli/dobbyflow_integration_test.go`, `dobbyFlowViewReader` and `TestDobby_ReadsEveryRunStateTheHubHoldsOverOneHub`
   - The test doc says each step leaves the hub clean for the next.
   - The view-reader step writes the prime dobby's state record (PID 4242, ticks-1) through `dobbyengine.UpdateState` and never removes it. The HubSlots, parked-slot and orphan steps read the hub with it present.
   - Evidence: diff part 8, lines 55 and 353–358.
5. **LOW · consistency** · `internal/battencli/teardownflow_integration_test.go`, `TestTeardownFlow_ResumesEveryHaltedRemovalOfOnePair`
   - The comment says the resume "must finish either way", meaning remote-only-left and local-and-remote-left.
   - The code recreates a missing local branch first, so only local-and-remote-left is ever resumed. The remote-only state never runs.
   - Evidence: diff part 17, lines 124–132.

Tool calls: none. Throwaway repositories created: none.
