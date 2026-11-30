```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (lens fix-code-correctness).

**Findings**

1. **MEDIUM.** `internal/landingshed/finalize_gather.go`, `timeToFinalize`, the new `if spent > medians[current]+window { return 0, false }`.
   - A run just resumed after a halt or pause is treated as overdue and is never waited for.
   - `spent` is `now - rowEnteredAt(...)`. That returns the first `StartedAt` of the last visit when it is of the current row (`rowVisits` still keeps `start` as the first entry's start), or otherwise the last visit's end. Both include idle time.
   - Concrete input: medians `Describe` 5m, window 10m, `Current: "Describe"`, `Running: true`, and a last history entry `{Describe, stuck, StartedAt: now-5h, At: now-4h55m}` followed by a resume. `spent` is 5h, which exceeds 15m, so the result is `0, false`, although the run may reach Finalize within minutes. The same happens to a run paused between two rows and resumed.
   - Before the fix, idle time only zeroed the current row's median, and the run stayed due.
   - The fix also now defines row time as excluding gaps for medians (F7), but includes gaps in `spent`. The texts ("has spent more than ... there") do not say that idle time counts.
   - The status file has no start stamp for the call under way, so a full remedy may not be available. If so, the limit should at least be stated.

2. **MEDIUM.** `finalize_gather.go`, `rowVisits` span `StartedAt`..`LastAt` (F7).
   - The F7 premise, that halt and operator gaps count as row time, still holds for folded entries.
   - `appendOrFold` (`internal/shedengine/run.go`) folds identical budget-exempt Stucks, keeping the first call's `StartedAt` and setting `LastAt` to the latest verdict. A halt resumed hours later that halts the same way is therefore one entry whose span includes the whole gap.
   - Concrete input: `{StartedAt: 0, At: 2m, LastAt: 5h, Repeats: 1}` gives `length` 5h, and that feeds `rowMedians`.
   - The new `TestRowMedians` "Plan" value pins the span to `LastAt`, as F6 asked.
   - The change description's "so the time between two entries does not count" is literally true, but gaps between calls still count inside a folded entry.

I found nothing else:
- `gatherBatch`'s moved own-entry read and split pause check behave on found, not found, outcome set, and read error.
- The changed signatures of `timeToFinalize` and `runsDue` have all their callers updated.
- The new rows for the own-entry outcome, the overdue run, the dead entry, the failed pause read, the gap and folded medians, and the Finalize first-pass test each fail with their defect in place. The two failed-queue-read rows would still end at 0 wait if their `stop` branch were dropped, so they pin only "does not wait", which is what they claim.

Tool calls made: none.
