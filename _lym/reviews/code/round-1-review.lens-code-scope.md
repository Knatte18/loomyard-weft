```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and checked that every goal point is built.

**Goal points** (the record has no `Added after Discussion` entries and no `## Rulings`):
- **G1:** if a caller outside a Go driver reports a beam-stopped loop first, the run is written failed with cause `loop-ended-by-lym-for-resume`. The dobby's pass should then pick up that failed run and re-step it, "as the driver's resume_stop row does".
- **G2:** this records that the earlier run's arbiter accepted the gap (F5) and left this work outside that run. It asks for no code, so no change needs to build it.

**Changes and what they trace to:**
- **C1** `internal/shedverbs/loopenvelope.go`: `ResumeStopFailure` and `interruptedCauseText`. Traces to G1, as the way to detect the failure.
- **C2** `internal/battenshed/deps.go` `ResumeStop` seam, wired in `internal/battencli/wire.go:1276-1278`. Traces to G1.
- **C3** `internal/battenshed/innerrun_resumestop.go` (new), the `haltedStep` hook (`innerrun.go:914`) and the `innerrun.go` field and doc lines. Traces to G1, as the re-step itself.
- **C4** `innerrun_memory.go` `ResumeRestep` record. Forced by C3: the once-per-halt state has to persist across passes.
- **C5** `HaltQuiet` resume clause (`innerrun_haltquiet.go:84`), plus the `childHaltQuiet` doc (`dobbyreads.go`) and the `RunView.ChildHaltQuiet` doc (`dobbyengine/passes.go`). Traces to G1: without it the dobby would hold the pass on a quiet halt.
- **C6** `reviveDeadDriver` moved to `innerrun_haltquiet.go`, and the ratchet entry lowered from 1271 to 1225 (`cmd/lym/filelength_test.go:30`). Forced by C3 under `PATTERN-file-length`: a listed file may only shrink.
- **C7** `internal/battenshed/doc.go` and the `internal/dobbyengine/doc.go` line (commit ce43b61, which keeps `doc.go` at 1000 lines). Forced by C3 and C5, since both docs would otherwise be stale.
- **C8** `innerrun_halted_test.go` (new test and new `HaltQuiet` rows) and the `loopwait_test.go` `ResumeStopFailure` assertions. Forced by C1, C3 and C5.

No change is unrequested scope.

**What builds each goal point:**
- **G1:** C1, C2, C3 and C5, with C4, C6, C7 and C8 forced by them. It is only partly built; see findings 1 and 2.
- **G2:** nothing to build.

**Findings:**

1. **BLOCKING, scope**, at `internal/battenshed/innerrun_resumestop.go:56-62`.
   G1 asks for the re-step "as the driver's resume_stop row does", but the diff re-steps only once per stop key.
   - The key is state, row and history length (`innerrun_binaryrestep.go:51`).
   - `p.resume` is reset only inside `haltedStep`, and only when the status is no longer a resume stop. It is never reset when the child is seen running.
   - `WriteFailedStop` appends no history entry (`shedengine/failedstop.go`). So a second beam stop of the re-stepped child at the same row, before any step finishes, yields the same key. That key already has `spawned=true`, and the run stays halted.
   - The driver's row has no such limit: a resume re-step counts toward no re-step cap (`sheddriver/driverules.go:274`, `:307`).
   - The test `OncePerHaltAndAcrossARestart` (`innerrun_halted_test.go:690-697`) pins this behaviour as intended. The harness's `call` ends each call with the child read as running (`innerrun_halted_test.go:~507-512`), so the second `call` is a re-halt after the child ran, not only a restart.
   - Correctness may report this too; the handler should dedup.

2. **BLOCKING, scope**, at `internal/battenshed/innerrun_resumestop.go:65-72`, using `driverAtWork` (`innerrun.go:649-672`).
   G1 is not built for an llm-driven child whose own driver reported the dead loop first. The summary names that case itself ("such as an llm driver's step").
   - After that report the driver strand stays live and parked, and `driverAtWork` counts a live strand as a driver at work, so no spawn ever happens.
   - `lym loom start` would resume a parked live driver (`loomcli/start.go:410-424`, `parkedLive` → `resumeParkedDriver`). It would also replace a retiring one (`start.go:359-366`).
   - No attempt is counted while the driver reads as at work, and `nextAt` moves one notice probe ahead each time. So `HaltQuiet` turns false at every probe, and the dobby gives a useless pass per probe for as long as the run stays halted.
   - The `ErrChildNotParked` and `ErrChildDriverBusy` classes in the refusal log (`innerrun_resumestop.go:75`) arise only with a live strand (`start.go:426`, `:457`). This path never spawns over a live strand, which confirms the gap.
   - This overlaps the correctness lens; the handler should dedup.

I made no tool calls and created no throwaway repositories.
