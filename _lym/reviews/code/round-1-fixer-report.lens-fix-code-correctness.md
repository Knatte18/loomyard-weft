```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (`orchsettles.go`, `importance.go`, `replayer.go` and their tests) through the fix-code-correctness lens.

I found no BLOCKING or MEDIUM findings and one LOW.

**LOW. `internal/reportengine/orchsettles.go`, `settleTimeOf` and `movedOnAt`: a negative settle time is possible.**
- Take a hand-back record whose `At` is later than the next entry's `StartedAt`. A history entry written before the record, or a folded entry, can produce this.
- `movedOn.Sub(record.At)` is then negative. That negative value goes into `secondsByClass` and drags the median down.
- `StartedAt` is the start of the step's call, so the hand-back normally precedes it.
- I found no writer that produces this ordering. It is an edge case, and I would not require a fix.

Checks that held:
- **`computeOrchSettles` grouping:** with two records at one index and equal `At`, the first is kept, which is stable. Indices come out sorted, so the order is deterministic.
- **Negative stop index:** `HistoryLength` of 0 gives index -1. `settleTimeOf` returns false for it, so it is left out as before.
- **Unparsable `StartedAt`:** `movedOnAt` returns false and the stop counts as unsettled. It does not fall back to `At`. This matches the review's "parsed when non-empty".
- **Test row, hand-computed:**
  - Index 0, latest record `At` +90s, next `StartedAt` +120s: 30s.
  - Index 2, record `At` +5m, `StartedAt` +20m: 900s.
  - The median of 30 and 900 is 465, with `Settled` 2 and `OverChase` 1 (only 900s is over the 10-minute threshold).
  - `unsettled` has index 4, the last entry, so no later entry exists.
  - `review-stall`: the entry after the stop is Finalize at `at(30)`, with no `StartedAt`, so it uses `At`. The settle is 35940s, unchanged.
- **Red-check results:** each break failed the expected test.
  - Ignoring `StartedAt` failed the weeks row.
  - Restoring `KindSettle` and `KindTriage` to `importantKinds` failed the two new routine rows.
  - Keeping the first record per stop failed the weeks row.
- **`Important`:** `go-rule` and `ly:DOBBY` fall through to `callerOf`, which returns the label unchanged, so they are routine. The bare `tackler` matches the role, so it is important. `ly:orch` still passes, and `ClassLymSettle` still short-circuits.
- **`Replayer.Apply`:** a failed digest write now logs and returns the zero `ReplayResult`, as on success. `logger` has no import cycle, since `record.go` already imports it, and `fmt` is still used.
- **Callers of `settleTimeOf`:** `computeOrchSettles` is the only one, and it was updated. Other uses of `entryStamp` are untouched.

Calls made:
1. `grep -rln` for `hubevents.Important`, `DigestFileRel`, `HubDigestFileName` and `importantOnly` under `internal` and `cmd`. I wanted to see whether tests outside the three gated packages depend on the old important-by-kind behaviour. Only `hubevents` and `reportengine` tests reference it, and the gate ran both packages green, so no caller is left broken.

No throwaway repositories created.
