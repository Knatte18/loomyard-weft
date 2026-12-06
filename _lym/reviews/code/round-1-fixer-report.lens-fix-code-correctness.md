```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1/F2/F3 change set in `internal/sheddriver/tackler.go` and `tackler_test.go` (commit 7db3afafb).

I traced one concrete input through each changed branch and found nothing wrong.

- **F1, `settleExisting` verdict branch** (`tackler.go:158-165`):
  - Input: a verdict on disk, an attempt record with an empty guid, and a marker for the same attempt with guid `m`. It reads the marker, takes `m`, and stops `m` once.
  - If the marker read errors, is absent, belongs to another attempt, or holds an empty guid, it keeps `attempt.StrandGUID`. The call still concludes, so a failed marker read never fails the call.
  - The new Rerun row (owned marker, `wantStopped ["marker-guid"]`) fails when the branch stops `attempt.StrandGUID` instead, which the red-check run confirmed.
- **F2, `attachAndConclude`:**
  - Moving the `guid == ""` fallback ahead of the not-found check changes nothing for the found path, which still gets the same guid.
  - Input: no live run, no verdict, `attempt.StrandGUID = "old-guid"`. It stops `old-guid` once, then `conclude` hands back as missing. The updated Rerun row expects this.
  - If both the guid and `result.StrandGUID` are empty, `StopStrand("")` is called. The review says that matches no strand, and I did not re-check `stop.go`.
- **F2, `concludeWait` re-attach branch:** the guid and `stop` are now set before the not-found test. On the found path the loop continues with the same values as before, so no caller changes. On the not-found path it calls `stopAndConclude(attempt, stop, guid)`, which stops once and concludes.
- **F3, exact stop count** (`runStops + len(stoppedGUIDs) == wantStarts`):
  - Rows that start a strand: the verdict and failure paths stop through `run.Stop` and the re-attach paths through `StopStrand`, so the sum is 1.
  - Rows that start none (the start-error row) sum to 0, and the refusal rows return before the check.
  - The red-check run with a double `stop()` made the count 2 against 1 on the verdict rows, so the check catches a double stop.
- **Callers:** no signature changed (`stopAndConclude`, `conclude`, `concludeWait`, `attachAndConclude` are all as before), so every caller still holds.

Untested but below the rubric's bar, so not a finding: `concludeWait`'s re-attach not-found branch has no test row. The red-check run of the `attachAndConclude` break was caught by a Rerun row only. A missed stop there leaks a strand and corrupts no record.

Further tool calls: none, because the context already held every changed file, the review and the red-check output. No throwaway repositories created.
