```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code the fix changed through the correctness lens. I made no further tool calls.

**MEDIUM: `internal/gitexec/gitexec.go`, `runCoreWithin`. The host wait is now read before the pause hold, and nothing reads it again afterwards.**
- `awaitHost` runs first and `pauserecord.Network` second, as F3 asked.
- Take a call that is held by a pause for an hour. A failure that another process notes on its host during that hold is never seen by this call.
- The call then runs into a host with a standing wait. Before the reorder, the wait was read right before the run.
- `started` is the `readAt` from before the hold. A failure of this call then counts as already noted, because the other process's `Since` is later than `started`, so the wait does not lengthen.
- A fix that keeps F3's intent would re-read the wait after `Network` returns. It would use a limit of zero, or the same limit, so a standing wait is still honoured and `started` is fresh.

**LOW: `internal/runpusher/start.go`, `StartMilestone`. A failed mark with a successful start returns `(true, err)`, and the callers treat that as a failed start.**
- `errors.Join(markErr, startErr)` returns a non-nil error even when the pusher started.
- Both call sites check `err != nil` first and return false. They are in `internal/loomcli/wiring.go` (the `StartPush` closure) and `internal/battencli/commitstatus.go:175`. Both log "the pusher did not start" although it did.
- The function also logs its own Warn, so the failure is logged twice.
- Returning only `startErr` after the Warn, or documenting that the caller reads `started` before `err`, would remove the false report.

**Checked, no finding:**
- `hostwait.Wait`: `readAt` is taken before the read. The limit is asked once and only when a wait stands. A zero cap refuses any wait. The refusal returns before any sleep.
- The `awaitHost` named results compile and `errors.As` on `outlasts` is sound.
- The refusal path returns before `noteHostOutcome`, so a refusal does not lengthen the wait.
- Corrupt-record healing in `NoteNetworkFailure` and `NoteSuccess`.
- The F10 and F12 argument and URL changes.
- The F2 branch in `awaitDue`. `entry` is the pre-clear read, so `Landings` is intact for the check.
- `installHostWaitLimit` excludes internal-annotated commands and detached children, resolves the cap lazily, and returns before installing anything when there is no strand.
- Each added test fails with its defect in place, per the red-check output in context: the limit rows, the corrupt-record rows, `TestNoteHostOutcome`, `TestStartMilestone`, and the integration tests for the push URL, the `-u` flag and the refusal's `Timeout`.

**Test-harness hazard (not a defect in shipped code):**
- `TestRunGit_ACallWhoseHostWaitOutlastsTheLimitRunsNoGit` has a fake `Sleep` that does not advance the clock.
- If the limit check in `hostwait` regresses, `Wait` spins forever on that fake sleep and logs each loop. The fixer's red-check run OOM'd on exactly this.
- It is a hazard only when that code is broken.

Throwaway repositories created: none.

Calls made: none.
