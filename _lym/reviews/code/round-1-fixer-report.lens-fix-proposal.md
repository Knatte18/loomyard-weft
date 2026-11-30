```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that were carried out as proposed (fix-proposal lens).

**1. MEDIUM: the overdue rule (F2) also drops runs that were just resumed**
- **Changed text:**
  - `internal/landingshed/finalize_gather.go#timeToFinalize`: `if spent > medians[current]+window`
  - the "has spent more than … beyond its current row's median there" sentences in `doc.go`, `template.yaml`, `PATTERN-landing.md` and `summary.md`
- **Summary:** `spent` is wall clock since the row was entered, idle time included, so a run that was paused, halted or hibernated and then resumed is "overdue" the moment it resumes.
- **Evidence:**
  - `rowEnteredAt` returns the first visit's `start` when the history's last visit is of the current row. Otherwise it returns the previous visit's `end`.
  - Case A: Describe halts at 22:00 and is resumed at 08:00. `spent` is about 10h against 5m + 10m, so the run is not waited for, although it may reach Finalize within minutes.
  - Case B: a run paused before Describe is resumed hours later. The last entry is Review's, and a pause writes no entry, so the result is the same.
  - Before the fix both runs got an estimate of the later rows' medians and were waited for.
  - It is also inconsistent with the F7 change: medians now exclude gaps and `spent` does not.
  - The status file stores no start stamp for the call in progress, so the code cannot hold the stated "spent … there".
- **Direction of the error:** it only misses a batch. If no sound change exists, the texts should say the time is counted from when the row was entered, idle time included.

**2. LOW: F7 still counts idle time inside a folded entry**
- **Changed text:** `rowVisits` and the `rowVisit` doc comment, and `summary.md`'s "the time between two entries does not count".
- **Summary:** a folded entry's span runs from the first call's `StartedAt` to `LastAt`, so the gaps between the folded calls still inflate the medians.
- **Evidence:**
  - `internal/shedengine/run.go` `appendOrFold`: "A fold keeps the last element's At and StartedAt … It sets LastAt to entry.At".
  - What folds is identical budget-exempt Stucks, such as a halt resumed hours later that halts the same way. That is the halt/operator gap F7 set out to remove.
  - The new `TestRowMedians` `folded` case, which F6 proposed, pins `LastAt - StartedAt` (8m for a 2m first call).
  - `StartedAt`→`At` would count only the first call and drop the gap.

I found nothing against F1, F4, F8, F9 or F10. For F10, the daemon-wakeups scan list already omits other files that the doc bullets name.

Tool calls:
1. `grep` of `cmd/lym/daemonwakeups_test.go` for landingshed, parentlock and battenshed paths. My context did not hold the guard's declared file list, which I needed to judge the F10 bullet.
