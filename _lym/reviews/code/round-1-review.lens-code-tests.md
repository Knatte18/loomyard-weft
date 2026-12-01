```yaml
lens: code-tests
outcome: reported
```

code-tests lens: for each behaviour the diff adds or changes, the test row that pins it.

**Behaviour → pinning test**

1. `gateStuckCause`, chair path: an exhausted gate whose failed entry is a parent gate gives `gate-parent`. Pinned by `TestMultiLLMProducer_MapsTheLeadResult`, row "done with a gate that failed on an entry only the parent settles".
2. `gateStuckCause`, chair path: an exhausted gate that failed on another entry after the parent entry passed keeps `gate-attempts`. Pinned by the row "…on another entry after the parent's entry passed".
3. `gateStuckCause`, writer-seat path, gives `gate-parent`. Pinned by `TestMultiLLMProducer_MapsAWriterThatEndedTheStep`, row "a gate that failed on an entry only the parent settles names the gate-parent cause".
4. A producer with no `ParentSettlesGates` keeps `gate-attempts`. Covered only indirectly: the existing `gate-attempts` rows now run with `ParentSettlesGates("drift")` set. No row builds a producer without the call.
5. `darnWriteEntry` wires `ParentSettlesGates(gateDrift)`. Pinned by `TestDarnWriteEntry_HappyPath` (`entries_darnwrite_test.go:150-160`).
6. `decideDrive` hands back a blocked `gate-parent` stop, both within the bound and at an arbiter-first row. Pinned by `driverules_test.go:114-115`.
7. `classOf` gives `ClassRunQuestion` for a blocked `gate-parent` stop. **None.** Neither `driverules_test` nor `lymsettle_test` has a `gate-parent` row; `lymsettle_test.go:73-106` asserts `wantClass` only for other causes.
8. `awaitStart` keeps waiting while a wait record names the child. Pinned by spawn_test "a child queued for a gate slot is waited for past the start window".
9. `awaitStart` restarts `RecordWait` once the child leaves the queue (the `case queueWait > 0` branch). **None.** In the queued test the release goroutine removes the record and writes the running record at once, so the next expiry returns from `case recorded()`. The reset branch is reached only by a race.
10. `nextQueueWait` doubles up to `slotQueueWaitCeiling`, with the production base `slotQueueWaitBase`. **None.** Nothing observes the doubling or the ceiling, and the test overrides the base.
11. `queuedForSlot` with empty `WaitDir`, or a `ReadWaits` error, reads as not queued. **None.**
12. A missed window ends the child and starts one fresh child. Pinned by "a child that misses the start window is ended and a fresh child started".
13. A miss on both starts ends each child and returns the error. Pinned by "…misses the start window on every start is ended each time".
14. A failed end returns an error with no fresh start. Pinned by "a child that cannot be ended is an error with no fresh start".
15. A child that exits before recording, now on the multi-start loop. Pinned by the existing exited rows in `TestStartCapture`. Unchanged; I did not re-read them.
16. A start error on the second start (`startDetached` error after one miss). **None.**
17. `endChildren` in production calls `runproc.EndRole` for `RoleCapture` under the owner. **None** at this tier: every spawn_test row injects `end`.
18. `driftcli` and `loomcli` pass `WaitDir` (`gateslot.WaitDir(anchor)`) to `StartCapture`. **None**: no test in `internal/loomcli` or `internal/driftcli` mentions `WaitDir`.
19. `daemonwakeups_test` lists `spawn.go`. This is the guard itself, and it covers the file.
20. Judge, fragment and rubric wording. Exempt as stencil static prose.

**Findings**

1. MEDIUM · design · `internal/driftengine/spawn_test.go` (`TestStartCapture`)
   - Summary: no test pins the window restart after the child leaves the queue.
   - Evidence: the `case queueWait > 0: queueWait = 0; window.Reset(req.RecordWait)` branch (`spawn.go`, diff 006 lines 227-229) is never reached deterministically. In the queued subtest (diff 006 lines 322-359) the release goroutine removes the record and calls `writeRunning` together, so the expiry returns through `recorded()`.
   - Missing row: the child leaves the queue, stays unrecorded for less than `RecordWait`, and must then be recorded with no end.
2. MEDIUM · design · `internal/driftengine/spawn_test.go`
   - Summary: no test pins the queue-wait backoff (base, doubling, 30s ceiling), and no test pins that an unreadable wait directory reads as not queued.
   - Evidence: `nextQueueWait` and `queuedForSlot`'s error branch (diff 006 lines 238-262). The fixture overrides `queueWaitBase` to 1ms (line 304), and no row asserts the sequence or the error path.
3. LOW · design · `internal/sheddriver/stopidentity.go`, the `classOf` gate-parent case
   - Summary: no test asserts that a `gate-parent` stop is classed `run-question`.
   - Evidence: diff 009 lines 54-55. `lymsettle_test.go:73-106` asserts `wantClass` only for board-claim, agent-failure, bounce-budget and gate-attempts.
   - Missing row: a `gate-parent` row with `wantClass: stopclass.ClassRunQuestion`.
4. LOW · design · `internal/loomcli/driftwiring.go:442` and `internal/driftcli/cli.go:203`
   - Summary: nothing pins that either caller passes the worktree's gate wait directory.
   - Evidence: grepping `WaitDir` across `internal/loomcli/*_test.go` and `internal/driftcli/*_test.go` returned nothing. If either line were dropped, the queue wait would silently turn off: an empty `WaitDir` reads as never queued.
5. LOW · design · `internal/driftengine/spawn_test.go:352`
   - Summary: the queued subtest waits out a fixed 100ms of real time to show that `StartCapture` has not returned.
   - Evidence: `case <-time.After(100 * time.Millisecond)`. That is wall-clock dependence, against the testing rule on clocks. It cannot flake red, but whether it reaches the queue-check path at all depends on timing.
6. LOW · design · `internal/driftengine/spawn.go`, `StartCapture` loop
   - Summary: no test covers a start error on the fresh start after a miss.
   - Evidence: diff 006 lines 110-114 return `startDetached`'s error on start 2, after the first child was ended. No row makes the second spawn fail.

No throwaway repositories created.

Tool calls:
1. grep of the sheddriver, loomcli, driftcli and driftengine tests for `StuckGateParent`, `ClassRunQuestion`, `WaitDir` and the queue helpers, plus the range's diffstat: the manifest held no test-side search for these symbols.
2. grep for `classOf(` and `ClassGateAttempts` in the sheddriver tests: to find where stop classes are asserted.
3. grep of `lymsettle_test.go` for its class rows: to confirm whether any row covers `gate-parent`.
