```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function, branch and error path the diff adds or changes.

**Case list**

1. **`TestBeamHubFlow` setup** (`beamhub_integration_test.go:37-43`). Case: one `CopyHub` plus a beam `b` and a task pair `p`. A failed `machinename.Name()` fatals before any step runs. Correct.

2. **Gating** (`if !t.Run(...) { return }`). Case: a step fails, so `t.Run` returns false and the flow stops. Correct.
   - Case: run one step alone with `-run TestBeamHubFlow/HereAdopts...`. The steps filtered out report true, so `HereAdoptsTheSubjectOfItsWorktree` runs without the board entry `b`, which only the step before it seeds.
   - `hereSubject` then finds no open beam project and returns `no_subject` (`here.go:37-40`). The `FromABeam...` row fails, though `b` is in fact a beam.
   - Finding F1.

3. **Step `AnAdoptFromABeamOrATaskPairRefusesASlugOffTheBoard`**. Case: first step, no board entry `ghost`, the same hub state as the original. From `b`: `adopt.go:247` gives "is not on the board". From `p`: `ResolveBattenPrime` refuses and names the prime (`cli.go:105`). Correct.

4. **Step `TheHoldCheckSeamsOfASubjectOwnedElsewhereNameTheRerun`**. Case: after step 1, which writes nothing on a refusal (step 3's no-holds assertion would catch a write).
   - `UpsertTask(b)` then `SetOwners(otherbox, Beam)` on a fresh entry; no Takeover is needed.
   - `deps.Check(b)` goes through `hubCheckDeps`, then `runCheck`, which refuses because the subject is owned elsewhere.
   - `deps.Fix("root", 1000, ...)` goes to `failedEnd` (`fixloop.go:221-261`): it reads the tasks, finds no own front task and no other open front task, and takes the limit branch. That branch returns one `fixLimitLineOpening` line ending in `run &lt;rerun&gt;` and writes no hold and no task.
   - Correct, and it leaves nothing that step 3's no-holds assertion would trip on.

5. **Step `HereAdoptsTheSubjectOfItsWorktree`**. Case: `b` is owned by `otherbox` from step 4.
   - `SetOwners{Machine: here, Beam, Takeover}` overwrites the owner (`ownerplan.go:67`). Without Takeover the owner would have stayed `otherbox`, so the flag is required and right.
   - Prime row: the prime owner is unset, so `owned_here` with subject root.
   - Beam row: `Effective(b)` is this machine, so `owned_here` with subject `b`.
   - Holds: none written by any earlier step.
   - It reaches the same `hereRequest` branches as the original. Correct.

6. **Step `ACheckFromABeamExitsZeroWhileOneRuns`**. Case: board entry `b` now exists and is owned here; the prime owner is unset; no holds.
   - `checkCmd` resolves the prime from the beam (`check.go:507-521`), then calls `runHoldCheck(root)`.
   - It finds the planted hold over root, `Check` loses the held lock, `Ran` is false, so `already_running` and exit 0.
   - The `b` entry and its owner play no part in the root path. The lock's `t.Cleanup` releases it when the step ends. Correct.

7. **Step `DropBoltHoldLeavesNoBoltHoldEntry`**. Case: the root hold from step 6 still stands, and `b` is now a real beam on the board.
   - `dropBoltHoldEntriesOnce` collects the slug-scope bolt-hold entries `a` and `b` and calls `SyncBoltHold` (`holdcheck.go:417-436`).
   - The assertion is exact (only `c` remains), so leftover state can only make it fail, never pass falsely. Correct.

8. **`TestReadDeployState`, shared hub and sequential rows** (`deploy_integration_test.go:43-91`). Correct in every case run:
   - `seeded` starts empty, so the first row run, alone or not, always commits its own landing config.
   - Rows sharing `listing` commit once.
   - A row that fatals after its seed leaves `seeded` matching the Bolt.
   - A `seedLandingConfig` that fatals before its commit leaves `seeded` unchanged, so the next row rewrites and commits again.
   - `old` and `head` are taken once before any Bolt commit. The Bolt commits do not move the prime's HEAD, the same order as the original's per-row seed after its `CommitFile`.
   - The rows no longer call `t.Parallel()`, so the shared `seeded` variable has no data race.

**Findings**

- **F1. Severity: LOW. Class: design.**
  - Location: `internal/adoptcli/beamhub_integration_test.go:101-127`.
  - Summary: `HereAdoptsTheSubjectOfItsWorktree` depends on the `UpsertTask(b)` that only the step before it makes. Run alone with `-run`, its beam row fails with `no_subject` rather than testing `--here`.
  - The original test seeded its own entry. No other step has an unstated dependency on an earlier step. The flow's doc comment says steps build on earlier state, but neither the comment nor the step says that this step can't run alone.
  - Evidence: `beamhub_integration_test.go:71-73` (the only `UpsertTask` of `b`), `here.go:37-40` (`no_subject` for a worktree that is not an open beam project), and the deleted `TestCommand_HereAdoptsTheSubjectOfItsWorktree` (diff lines 79-85), which seeded the entry itself.

No other correctness defects in the diff.

**Tool calls**
- Read `holdcheck.go:286-325` and grepped the limit lines of `fixloop.go`: the manifest had only the signature of `hubHoldCheckDeps`, not its `Check`/`Fix` bodies or the limit branch.
- Read `fixloop.go:215-262` and grepped `checkCmd`/`hubCheckDeps`: to check whether `Fix` at the limit writes a hold or task, and how `check` reaches `already_running`.
- Read `check.go:504-534`: the body of `checkCmd`, to check whether a check from a beam reads the beam's board entry or owner.

I created no throwaway repositories.
