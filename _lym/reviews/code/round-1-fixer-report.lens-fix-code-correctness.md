```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check, through the correctness lens, the code the fixer changed in `listing.go`, `dobbyreads.go` and the three test edits.

**Findings**

1. LOW: `internal/battencli/dobbyreads.go`, the new `readOnly` row of `TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns`.
   - **Summary:** The row's "no pusher started" assertion cannot fail, because the recording `start` is not wired into `readDobbyRuns`.
   - **What the row catches:** Removing the `acts != nil` guard is caught, since nil `acts` then dereferences and panics. The red-check confirmed the row fails.
   - **What it misses:** A regression where `readDobbyRuns` passes a non-nil `runActs` (a real pusher and `hubCodeTipDeps`) stays green. The row only asserts that the run is listed, and an acting listing lists it too.
   - **Evidence:** the row sets `readOnly: true, want: nil`, and `start` is passed only on the `DobbyRuns` branch. The review's F2 fix named this fallback.

2. LOW: `internal/battencli/dobbyreads.go`, the F3 re-judge in `dobbyRunViews`.
   - **Summary:** Only `view.Run` and `view.Verdict` are refreshed after the second `Judge`. Fields derived from the first `reading` or `view.Run` keep their first-judgment values.
   - **Evidence:** `view.NoSlot` (the `Parked && DependencyPending` branch), `view.ChildDriverLockHeld` (read only when `view.Run == Parked`) and `PairKept` are all set before the settle. If the re-judge moves the run into or out of `Parked`, they go stale.
   - **Likelihood:** Low, since a code-tip wait is unlikely to be `Parked`. The review's fix named only `Run` and `Verdict`.
   - **Test coverage:** No test drives this branch, as the commit message states.

3. LOW: `internal/battencli/dobbyreads.go`, `DobbyViewReader.runs`, the stamp comparison.
   - **Summary:** A listing written by an older binary has no `pid` key, so it decodes as `PID 0`, `StartTicks ""`. It matches a state record that holds `PID 0` and no start ticks.
   - **Evidence:** `listing.PID == record.PID && listing.StartTicks == record.StartTicks` has no `listing.PID != 0` guard.
   - **Likelihood:** Narrow. A live dobby writes its PID into the state record at start, so such a record should not exist. Adding a `PID != 0` guard would remove the case.

**Checked, no defect**

- **F1 write and read:** `recordListing` stamps `os.Getpid()` and `d.startTicks`, the same values `recordStart` writes into the state record. A re-exec keeps the PID and start ticks, so its listing still matches.
- **Stamp red-check:** Removing the stamp comparison fails the reader test at the "another process" and "earlier start" steps.
- **`ReadListing` callers:** The only callers are `runs` and `passes_test.go`, both updated to the new return type.
- **F3 scoping:** The inner `reading, verdict :=` shadows only inside the `if`, and both values are used. A failed `listing.Read` keeps the first judgment.
- **F8 skip:** Removing the skip fails `passes_test.go:595`.
- **F8 retry:** The retry step changes the runs before the failing tick, so `writtenListing` stays stale and the next tick writes. It pins "a failed write is not recorded as written", and would fail if `writtenListing` were updated before the write.
- **F6:** Replacing `listed[i].DriverLockHeld = lockHeld(...)` with a discarded result fails the live-half `cmp.Diff`.

**Tool calls made:** none. The context already held every changed file and the red-check outputs.
