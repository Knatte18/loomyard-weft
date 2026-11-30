```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set lens over this round's fix change set.

Unchecked findings: none. F8 is a single site with no set. F1, F2, F7, F9 and F10 were checked by search, and F4, F5 and F6 against the code and tests already in context.

1. **MEDIUM**: F7's `rowVisits` change (`finalize_gather.go`), the new `TestRowMedians` comment and the `folded` row.
   - **Summary:** idle gaps still count as row time inside a folded history entry.
   - **Evidence:** `shedengine/run.go:739-753` (`appendOrFold`) folds identical budget-exempt Stucks into one entry. It keeps the first call's `StartedAt` and sets `LastAt` to the latest call's time. The new span runs from `StartedAt` to `LastAt`, so it includes every halt-to-resume gap between the folded calls. Those are the consecutive halted calls F7's premise names. The test comment "timed by the calls' own spans and not the time between them" is false for a folded entry, and the `Plan` 8m row pins the gap-inclusive value.

2. **MEDIUM**: F2's `spent > medians[current]+window` cut together with `rowEnteredAt`, which F7 left unchanged.
   - **Summary:** a run resumed at the same row after a halt can be judged overdue the moment it resumes.
   - **Evidence:** `rowEnteredAt` returns the visit's first `start` when the last visit is of the current row. `spent` therefore includes the halt or pause gap that F7 removed from the medians. Take history `[Code halted at t0..t1]`, resumed 3 h later and running Code again: `spent` is over 3 h, which exceeds median plus window, so `timeToFinalize` returns not known and the run is never waited for. Before F2 it was still estimated from the later rows. The docs say "spent more than that time beyond its current row's median there", but the run was not in the row during the gap.

3. **LOW**: texts describing the wait that the F1 and F2 changes did not reach.
   - **Summary:** the lists of end conditions and the estimate descriptions are partly stale.
   - **Evidence, F1:** `landingshed/doc.go:52` ("The wait ends once no run is due, the queue holds a full batch or the minutes pass") and `template.yaml:35` ("the wait ends once no run is due, the batch is full or the minutes pass") omit the new exit when the caller's own entry is gone or has an outcome.
   - **Evidence, F2:** `finalize.go:214-215` (`Call` doc) and `config.go:82-83` (`BatchWaitMin`) still say it waits for runs estimated to reach Finalize in time, with no mention that overdue runs are dropped.

Tool calls made:
1. Grep for descriptions of Finalize's lock-queue order, to rerun F9's search; my context only held the narrower phrases.
2. Grep for batch-wait descriptions across docs, contracts and code, for the F1 and F2 sets; my context had not searched all of them.
3. Grep of the declared file list in `cmd/lym/daemonwakeups_test.go` and a read of `config.go` around `BatchWaitMin`, for the F10 and F2 sets; neither was in context. The list gave no finding.
