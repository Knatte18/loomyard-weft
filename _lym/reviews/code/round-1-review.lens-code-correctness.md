```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input and noted whether the result is correct.

**Functions and branches run**

`internal/gateslot/chooser.go`:
- `localOverrun`:
  - no records: gives 0, correct.
  - records more than an hour old, records of another host, records with no Placement or Choice, records with `LocalRunSec` 0 (the unread-queue record from `farmchoice.go:523`): all skipped, correct.
  - ratios 2, 3 and 4, where the second weighing had scaled by 2 (`300/(200/2)`): median 3, correct.
  - a single ratio of 0.5: gives 0, correct.
  - `LocalOverrun` 0 divides by `cmp.Or(0,1)=1`, so there is no division by zero, correct.
  - Order of "latest": `ReadRunRecords` returns files in name order, and the names start with the write-time UTC stamp (`runlog.go:267`), so walking from the end visits the newest records first. Correct.
  - Local `WallSec` starts once slots are held (`tierrun.go:257`), so slot waits do not inflate the ratio. Correct.
- `scaleRunTime`: overrun 0 leaves the run time unchanged; overrun 3 triples it. `localOverrun` never returns a value in (0,1], so scaling can only raise an estimate. Correct.
- `ChooseMachine`: scales the local fallback; the farm `runs[i]` use the unscaled fallback, so the farm path is unchanged. `LocalFinish` is the scaled wait plus the scaled run. Correct.
- `localWait`: both the recent and the retained figure are scaled, and a holder's remaining time is the scaled run time minus elapsed (test row: 300−50=250). Correct.
- `countsTowardRunTime`, `median` and `medianWall`: the refactor keeps the old predicate. `median` gives 3 for [2,3,4] and 2.5 for an even count of [2,3]. Correct.
- `Record`: copies `LocalOverrun`. Correct.

`lymnet/farmserve/scheduler.go`:
- `grantHeads`, past the mark and under the bound: the head is granted, `liveTrimSpent` is reset, then one live trim starts with `liveSince` = the oldest holder's `since`. Correct.
- `grantHeads`, over the bound with holders: hold set, one live trim started. The re-weigh after the live trim does not start another, because `liveTrimSpent` is still set. Correct.
- `grantHeads`, over the bound with no holders: `pass.trim` is set, `trimming` is set first, and the live-trim guard `!s.trimming` then blocks a live trim. Correct.
- Last holder released while a live trim runs: `pass.trim` stays false because `liveTrimming` is set. When `runLiveTrim` ends it calls `grant()`, which measures again (queue head present, slots free) and starts the full trim. Nothing gets stuck. Correct.
- `measured.err` (no root) or not measured (`again`): no live trim. Correct.
- Drain or update hold: `measure` is skipped or `grantHeads` returns early, so no live trim starts. Correct.
- `release` with no matching holder: `liveTrimSpent` is not reset. Correct.

`lymnet/farmserve/trim.go`:
- `trimLive` and `liveTrimmable` cut-off: cut-off = oldest grant − 1 h, matching Go's `mtimeInterval` (`cache.go:348,369`).
  - A file with mtime before the cut-off that a granted run looked up after its grant would have had its mtime set to at least the grant time, so the trim would skip it.
  - A file younger than an hour at lookup has mtime at or after the cut-off, so it is kept.
  - Runs granted after the trim started get the same guarantee, since their grant is later than `liveSince`.
  - Correct.
- `chooseTrim` with a zero `unusedSince`: the extra clause is false, so the full trim is unchanged. Correct.
- `pressure`:
  - held 6554 MB of 8192: past the mark, no hold. 6553 MB: not past the mark.
  - held 8211 MB: hold and past the mark.
  - free space under the floor: hold and past the mark.
  - cacheItems error: empty pressure.
  - All correct.
- `removeLeastRecentlyUsed` recheck: a missing or recently used build file is skipped and not counted as freed. Correct.
- `golang.go` `cacheItems`: on error, items are nil, so the loop does nothing. Correct.

**Findings**

1. **LOW**, design: `lymnet/farmserve/trim.go:176` and `:184`.
   - The `usedSince` stat and the `os.Remove` that follows are not atomic. A Go build in a running run can mark the file used and stat it between the two, then open it later after it is gone; the build then fails with "no such file", which a cache miss would not cause.
   - The window is microseconds, so the race is rare but real. The code says a used file "stays", and that is not guaranteed.
   - Evidence: `trim.go:176-184`; Go `cache.go:369` marks the file before the caller reads it.
2. **LOW**, consistency: `lymnet/farmserve/scheduler.go:473-474`.
   - The hold text appends "; new runs wait for a live trim to bring the caches back under it" to every hold reason. That includes the free-space reason ("the RAM root has N MB free, under its floor of M MB"), where "the caches back under it" points at the floor and misstates what lifts the hold.
   - Evidence: `scheduler.go:473-474`; `trim.go:126`.

No other wrong results, swallowed errors or inconsistent failure states were found.

Tool calls:
- `runlog.go` `ReadRunRecords`, `tierrun.go` start, `farmchoice.go` placement: to learn record order, what local `WallSec` measures, and how the records reach `Placement`.
- `runlog.go` record file naming, `tierrun.go` `runTierCommands` head: to confirm the record order is chronological and that wall time starts with slots held.

No throwaway repository was created.
