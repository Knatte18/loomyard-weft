```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (F1–F6).

**MEDIUM: the merge-wait deadline starts too early** (`internal/battenshed/land.go`, `landProducer.pull`)
- `deadline := p.deps.Now().Add(PrimeWaitBound)` is set before the first prime lock take and the first pull.
- `acquirePrimeLock` can itself wait up to `primeLockWaitBound` (`primelockwait.go`), which the `lock held past its bound` row reports as 10m0s. The pull's fetch also counts against the deadline.
- Concrete case: the lock is contended for nearly 10 minutes, then the first pull meets a merge. The row stops after little or no waiting, and its reason says "the merge still stands after 10m0s".
- `TipLanded` avoids this by setting its deadline only at the first miss (`if deadline.IsZero()`, `primewaits.go`). Setting it at the first `ErrPrimeMerging` result closes the gap.

**LOW: nothing tests the wrap that makes the wait reachable** (`internal/battencli/land.go`, the `Pull` closure)
- The two new rows feed `ErrPrimeMerging` straight into the fake seam.
- If the `errors.As` wrap is deleted, every test added or changed by the fix still passes, and a real `*fabricengine.ErrMergeInProgress` halts the row as it did before F1.
- A break here only halts the run, so the test-economy rule may not require a test. The fixer-report should at least not claim F1's wiring is covered.

I found no other wrong result or broken caller in what I checked:
- **Pull wait paths:** a pause, a pause-flag read error, a cancel, a transient error and a records stop each leave the loop correctly. The one `pull` caller handles `paused`.
- **Remote-refs lock in `readTrackingValues`:** nothing run under it takes the lock again, and no caller of `Fabric.Pull` holds it. It is released on every path.
- **Head read again in `readWarpAhead`:** a head equal to the upstream ends as level.
- **F4, F5, F6:** no code defect.

I created no throwaway repository.

Tool calls (1 of 6):
1. One `grep` and `sed` for the holders of the remote-refs lock, the lock test in `broadlocks_test.go` and `acquirePrimeLock`; none of these was in my context.
