```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness).

I found two LOW issues. I found no wrong result and no broken caller in the changed branch.

**LOW — `internal/shuttleengine/gate_test.go`, `PrepareHook`'s `if tt.stopped` block**
The output-file removal does nothing for the stop, and its comment gives a condition the row does not exercise.
- The comment reads "A stop from outside the waiting process, which records a run stopped only while an output is missing."
- `recordStop` decides from the record's `rs.OutputFiles`.
- The row seeds the record with `saveRunState(runDir, run.state)`, and `fixture.newRun` copies `withRunState`'s value as it is (`fixture_test.go:217-221`), so `OutputFiles` is empty.
- `stopOutcome` therefore returns `stopped` whether or not `out.md` exists, so the `os.Remove` can be deleted with no change in result.
- A real started record carries its `OutputFiles`. Setting `OutputFiles` in the row's `RunState` would make the removal and the comment true.

**LOW — `internal/shuttleengine/wait.go`, `handleGatedBoundary`'s doc comment (the caller of the changed behaviour)**
The comment no longer lists every way a gone-strand re-prompt can go.
- It says the resume happens, "The re-prompt is its first turn and counts as a delivered re-prompt", and a resume refused or failed before its strand registers ends the loop.
- A record found terminal now also ends the loop. No attempt is counted, and `finished` is true with a nil error (or `finalize`'s result after `Run.Stop`).

**Traced and sound**
- **Terminal record from `StopStrand`:** the record is left alone and `run.state` takes the record, so the old GUID is kept. `strand-2` is removed, then `strand-1` if removable, and the result is `died` with a nil error.
- **Terminal record after `Run.Stop`:** the same removals, then one `finalize(OutcomeDied)`.
- **`RemoveStrand(strand-2)` fails:** it logs a warning and still ends the run, leaving a live strand under the terminal record. This is the same best-effort handling as the failed-save branch.
- **Record read or write fails:** `run.state` is restored, `strand-2` is removed and the error is returned, as before.
- **Absent record:** it is written from the handle's copy, as `updateState` did.
- **Locking:** the one caller (`wait.go:661`) is not shown holding `recordMu`, which `updateRelaunchRecord` takes itself.
- **The new row against the original `updateState` code:** the record would name `strand-2` and `finalize` would overwrite `stopped`, so the row fails. The parent's `stopped && false` break also failed it.

**Outside this lens (the fix did not cause it)**
`stopOutcome` leaves a record `running` when all its output files exist, which is likely at a gated turn boundary. An external stop then removes the strand and the relaunch still starts the session again, so the F3 fix covers only stops that made the record terminal.

I created no throwaway repository.

Tool calls:
- Read `fixture.newRun` in `fixture_test.go`, because my context showed only its signature and I needed to know whether the seeded record carries `OutputFiles`.
