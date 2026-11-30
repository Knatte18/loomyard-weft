```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings.

1. **MEDIUM**: `finalize_gather.go` `timeToFinalize` overdue exit (F2) against `rowVisit.length` (F7). The two disagree on what counts as time in a row.
   - `rowVisit`'s new doc says "the time between two entries is no part of it", and the medians now exclude those gaps.
   - `spent` is still `now - rowEnteredAt`, and `rowEnteredAt` returns the visit's first `start` when the last visit is of the current row, so it includes every halt or pause gap.
   - Case: a run halts at `Describe` (the entry is recorded for that row) and is resumed hours later at the same row. `spent` is hours, so `spent > medians[current]+window` holds at once. The run is never waited for, though it may be a minute from finishing.
   - Before this change the same gap only zeroed the current row's median; now it removes the run.
   - The summary's "has spent more than `batch_wait_min` beyond its current row's median in that row" also counts idle time as time "in that row", against its own definition of a visit two paragraphs on.

2. **LOW**: the `TestRowMedians` doc "timed by the calls' own spans and not the time between them", and the same claim in the `rowVisit` doc and summary. A folded entry runs from `StartedAt` to `LastAt`, which includes the gaps between the folded calls. Folded entries are repeated budget-exempt Stucks (`appendOrFold`), which is where halt-and-resume gaps are likely. The next line of the test doc ("A folded entry spans to its last call") states the behaviour, but no text says those gaps are counted.

3. **LOW**: the change description's bullet "A failed read of the in-flight runs or the queue ends the wait with a warning". F8 made a failed pause-record read end the wait with the same warning, and the bullet does not name it.

4. **LOW**: the end-condition lists left stale by F1.
   - `internal/landingshed/doc.go` still says "The wait ends once no run is due, the queue holds a full batch or the minutes pass".
   - `template.yaml`'s `batch_wait_min` comment says "the wait ends once no run is due, the batch is full or the minutes pass".
   - Both got the F2 sentence but not the new end on the run's own entry being gone or having an outcome, which `gatherBatch`'s doc and the change description now state.

Checked with no finding:
- The four recipe comments, the orch role file and `docs/overview.md` agree on the wait clause.
- The `PATTERN-daemon-wakeups` bullet needs no twin in the guard's declared file list, which holds no `landingshed` file.

Tool calls (1 of 6):
- One grep over `cmd/lym/daemonwakeups_test.go`, `internal/landingshed/config.go` and `docs`/`contracts`/`pattern`, because my context lacked the guard's file list, the `BatchWait` doc and any other wording of the wait.
