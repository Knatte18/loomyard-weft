```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points, which form the code-scope lens.

**Decisions.** This is a decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries. The entry's `## Expected` gives two goal points:

- **G1:** While the run that made the landing commit is still at Finalize, the held-back push waits and is retried without a notice.
- **G2:** A notice goes out only once the run has halted, or its driver is dead with the landing still unrecorded.

**Per change:**

- **C1:** Adds the `RunLanding` seam to `ParentDeps` (`internal/runpusher/parent.go:53-56`) and its live form, which reads the status for running and probes the driver lock and the run lock (`internal/runpusher/parentseams.go:267-283`). It also adds the `lockHeld` probe (`parentseams.go:90-100`). This builds G1 and G2: it tells a run that is still landing from one that halted or lost its driver.
- **C2:** Adds the `blocker.landing` field and the marking in `unrecordedBlockers` (`parent.go:502-503, 533-543`). This builds G1.
- **C3:** Adds `refusal.awaited` with `await`, `hold` and `merge` (`parent.go:85-122`). It moves `decideParentPush` and `holdWholeParentPush` onto `hold` (`parent.go:663, 688`). This builds G1: the push is held back with no recorded refusal, so no notice goes out. It builds G2 too: a blocker that is not marked still records the reason and way forward as before.
- **C4:** In `pushParent`, a still-landing commit that no candidate carries is awaited (`parent.go:620-625`, the second commit `5fa51856`). This builds G1: the pass stays owed instead of reading as level.
- **C5:** `settleParent` merges the held causes and returns an owed retry while any cause is awaited (`parent.go:773-787`, doc comment at `:749-750`). This builds G1, the "retried" part.
- **C6:** The `doc.go` package doc paragraph (`internal/runpusher/doc.go:119-121`) is forced by C2–C5, since the package doc describes the parent push's hold rules.
- **C7:** The new test file `internal/runpusher/parent_settle_test.go` is forced by C1–C5, as the test of the changed behaviour.

**Per decision:**

- **G1** is built by C1, C2, C3, C4 and C5.
- **G2** is built by C1 and C3. The refusal path for a halted or dead-driver run is kept, and its third test row pins it.

**Findings:** none. Every change traces to G1 or G2 or is forced by a change that does, and neither goal point is left unbuilt. Two things I checked that are not findings:

- The diff does not check that the run's current row is Finalize. It stands in a running status with a held lock, which the change description argues for. That is a way of building G1, not a change outside it; whether the stand-in is exact belongs to the correctness lens.
- The way-forward text of an unrecorded commit is unchanged. The entry asks only that no notice goes out while the run is landing, not for new wording, so this is no scope gap.

Tool calls: none; my inherited context held the decision record, the diff, the commit log and the change description.

Throwaway repositories created: none.
