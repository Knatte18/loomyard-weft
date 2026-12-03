```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or fixes that is critical, find the test that pins it.

**Per critical behaviour, the test that pins it:**
1. **The marker stands before `Shuttle.Start` runs, with the attempt and its deadline and no strand.** This is the fix for the refused verbs. Pinned by `TestCall_SpawnPath`, through the `markerAtStart` assertion at `internal/shedarbiter/call_test.go:661`. On the old code the marker is absent at that point, so the assertion fails there.
2. **The marker gains the strand once the start returns.** Pinned by `TestCall_SpawnPath`'s existing `marker` assertion (`call_test.go:664`), which reads the marker inside Wait.
3. **A failed start removes the marker.** Pinned by `TestCall_StartFailureReleasesTheHold` (`call_test.go:675-690`). No earlier test set `startErr` (grep shows it only at `:41`, `:77-78` and `:680`), so the test is not redundant. It is not a narrow test that a broad one could hold either: `TestCall_VerdictOutcomes` covers how a started arbiter's end becomes the envelope, and it carries no marker or error-text assertion.
4. **A failed record stops the started strand and refuses.** Pinned by the changed `TestCall_VerdictOutcomes` row "a marker that cannot be written stops the started arbiter and refuses" (`call_test.go:1352-1362`).
   - The old setup made the marker's directory a file. With the marker now written before the start, that setup would fail at the earlier write, Start would never run, and `wantRunStops: 1` would fail.
   - The new setup turns the marker path into a directory during Start, so the post-start write is the one that fails. The row still checks what its name states, and nothing was loosened.
   - Removing the marker after that stop is not asserted. A marker left behind there holds the stop only until the deadline, with no strand live, so it is not critical and raises no finding.
5. **A marker with no strand reads as not owned in `settleExisting`** (`call.go:168`). Pinned by no test. The `TestCall_Rerun` rows (`call_test.go:746-867`) write only markers that carry `"old-guid"`, and no row writes a strandless marker.

**Findings:**

- **MEDIUM**, class `design`, `internal/shedarbiter/call.go:166-168`: no test covers a later call settling a stop whose marker has no strand.
  - Evidence: `call.go:327-336` and `call_test.go:746-867`.
  - Why it is critical: Start blocks for the length of the arbiter's session. A driver that is killed or crashes during that time now leaves a strandless marker beside an attempt record with no strand, so this is the normal state on the revive and resume path, not a corner case.
  - If `&& marker.StrandGUID != ""` regressed, a call past the marker's deadline would take `stopAndHandOn` with an empty guid and call `StopStrand("")`. A failed stop returns an error (`call.go:408-409`), the driver hands the stop back as "the arbiter refused the stop", and every later call refuses the same way. The run's stop stays wedged until the marker is removed by hand.
  - Fix: add rows to `TestCall_Rerun` that write `ArbiterMarker{Attempt: 1, Deadline: attempt.Deadline}` with no strand:
    - one past its deadline, wanting `CauseMissing` and no stopped strand;
    - one before its deadline with a live strand, wanting one attach and the verdict.

Tool calls:
1. Grepped `internal/shedarbiter/*_test.go` for `startErr` and for strandless-marker literals. My context did not show whether any test outside the read spans set `startErr` or wrote a marker with no strand.

No throwaway repositories created.
