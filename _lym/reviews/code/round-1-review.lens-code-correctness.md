```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff in `internal/shedcli`, checking each changed function and branch against concrete inputs.

**Per function or branch: the case I ran, and the result**

- **`holdRunLock` (parity_test.go:96-106).**
  - If `MkdirAll` fails it calls Fatalf; if `AcquireWriteLock` fails it calls Fatalf. Correct.
  - The release is registered on the step's own `t`, so the lock is freed when that step ends.
  - Case: the stale-stamp step and then the loom busy step both lock `RunLock(f.location, SelfRunID)`. The first lock is released before the second step starts, so the second acquire does not block on its own process. Correct.
- **`seedLoomStatus(location)` (:84-93).**
  - It now takes a location the caller already resolved, so the resolve error path it used to have is gone, not swallowed.
  - The scenario's setup is the only place that resolves it, and it calls Fatalf on an error (:422-425). Correct.
- **Scenario setup (:419-429).**
  - If resolve fails or `WriteSeed` fails, it calls Fatalf, so no step runs against a half-built fixture. Correct.
- **Step loop (:445-449).**
  - When a step fails, `t.Run` returns false, the loop returns, and the later steps are not run. Correct.
- **`staleStampReconcilesBeforeALoomRecipeArms` (:223-239).**
  - Case: it runs first, on a hub no verb has stamped yet. `CommitFile` writes the old key. `shed step` runs, and its pre-run calls `hubgeom.ReconcileBeforeLoad` (shedcli/cli.go:192), which rewrites the key. Loom's arm then loads config strictly and finds no moved key. The held lock gives `busy` with code 1. Correct.
  - Case: the reconcile at cli.go:192 is removed. The shed path goes `armFromSeed` → `loomcli.ArmAt` → `armAt` (arm.go:282), and that path has no reconcile of its own; loom's reconcile lives only in loomcli's `resolvePersistentPreRun`. The strict load would then refuse on the moved key with an error that is not `busy`, so the code/kind assertion fails, and so does the base-file assertion. The test still catches the regression.
  - Every assertion of the deleted test is kept verbatim (diff lines 557-566 match :229-238).
  - Case: an earlier verb had already stamped the hub. The reconcile would be skipped and the test would fail loudly, not pass silently. The order puts the step first.
  - Effect on later steps: the hub base `loom.yaml` keeps `code.max_bounces: 2`. Both sides of each parity call read that same file, so it cannot make the two sides differ. No later step asserts on bounce budgets.
- **`parityLoomRunNoStatusFile` (:128-141).**
  - Case: it runs after the stale-stamp step. That step's busy refusal writes nothing (shedverbs/doc.go:46), so the busy path leaves no status file.
  - Both paths reach `loomPreRun`'s missing-status refusal (arm.go:599-600), as they did on the fresh pair. They do not agree on some leftover refusal instead. Correct.
- **`parityLoomStepRunLockBusy` (:160-218).**
  - Case: the second busy step over the same run-id. The trace sink is reset to a fresh `traceDir` at a new sink generation (logger/sink.go:307-315), so `trace_file` sits inside `traceDir` even though an earlier step had already armed the sink.
  - Each call rewrites `envelope_path`, and the recorded `scratch_dir` is the pair's. Correct.
- **`parityBattenStepRunLockBusy` and `parityBattenRunStateDone`.**
  - Their only change is taking `f.hub`. They run on the prime worktree with their own slugs, which no other step touches. Correct.
- **`parityLoomStatusSeeded` and `parityLoomPauseSeeded`.**
  - Each seeds a fresh status file over whatever was there before.
  - The pause step's leftover `PauseAfter` lives in the status file. Only the last step reads that file again, and it seeds it over first. Correct.
- **`seedBattenRefusedOutsidePrime` (seed_integration_test.go).**
  - Case: the shared pair already holds the `self` seed and a status file. No earlier step writes a `some-run` seed in the pair, so the `ReadSeed` absent-check still pins the refusal.
  - `_, err := writeSeed(...)` is a fresh declaration, since the earlier `err` is scoped to its `if`. Correct.
- **`parityLightweightWiringStatusSucceedsWhenRunRefuses` (:374-404, now last).**
  - Case: it runs after every other step. `armAt` runs `resolveRunID` (the seed is there), then `resolveRecipe` (tapestry), then the full `wire`, which fails at the model-spec parse (arm.go:301-308). That is before `loomPreRun` and before any leftover state could refuse first.
  - So the non-zero exit still comes from the broken `loom.yaml`, and `status` reaching the lightweight wiring still separates the two wirings. Correct.
  - The test only asserts a non-zero exit, not the reason for it. That predates this diff and is not something it introduced.

**Findings:** none. No changed function returns a wrong result, swallows or misreports an error, or leaves inconsistent state on a failure path.

**Tool calls**
1. Read `internal/hubreconcile/hubreconcile.go` `EnsureOrWarn`: my context did not show whether a failed reconcile only logs a warning or aborts, which matters to the stale-stamp case.

I created no throwaway repositories.
