```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F3 proposals the fixer carried out as proposed.

No findings.

**F1** (`settleExisting` passes `markerFound && marker.Attempt == attempt.Number` as `writeMarker`): I ran three cases through it.
- **Strandless marker, attempt strand set.**
  - `guid` is `attempt.StrandGUID`, so `extendDeadline` rewrites the marker with that strand and the new deadline.
  - `markerOwned` was computed before the write and stays false, so the switch takes the `attempt.Deadline.After(now)` branch and attaches for the extended remainder.
  - `settlerRefusal` now reads the extended marker deadline, which was the defect.
- **Strandless marker, attempt has no strand (a crash before the strand was recorded).**
  - `extendDeadline` returns early on the empty `guid`, so nothing is written.
  - The path still ends in `attachAndConclude` with an empty `guid`. That attach finds no live arbiter, so `handOn` runs and `finish` removes the marker.
- **Marker of a different attempt number.** `writeMarker` stays false, so another attempt's marker is not overwritten.

Writing a strand into a previously strandless marker only adds information. `settlerRefusal` reads only `found` and `Deadline`, so it is unaffected. The new test row fails with `markerOwned` in place, as the fixer's red-check showed.

**F3** (`doc.go`): each clause matches the code.
- **Start failure:** the failed-start path at `call.go:333` calls `RemoveArbiterMarker`.
- **Failed record after a successful stop:** the record-failure exit at `call.go:342` removes the marker after the stop succeeded.
- **Failed stop:** a failed stop at `call.go:340` or `call.go:409` returns with the marker standing.
- **"Until its deadline":** `settlerRefusal` judges `Deadline`, so the hold lapses at that deadline.

Throwaway repositories created: none.

Tool calls made: none; my context already held every file I needed.
