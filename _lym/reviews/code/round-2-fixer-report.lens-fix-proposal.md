```yaml
lens: fix-proposal
outcome: reported
```

Task: I challenged the F1 proposal the fixer carried out as proposed. There is one LOW finding.

**LOW: `internal/landingshed/finalize_gather_test.go#TestTimeToFinalize` (the `AtFinalize` and `AtFinalizeOverdue` rows) against the new `if at == finalize { return 0, true }` in `timeToFinalize`**

- **Summary:** the proposed rows still pass with the new early return deleted, so nothing pins the negative-estimate guard the proposal added.
- **Evidence:**
  - The test's `medians` map holds only `Code`, `Review` and `Describe`, so `medians["Finalize"]` is 0.
  - Without the early return, `left - min(spent, medians[current])` is `0 - min(spent, 0)`, which is 0 for `AtFinalize`.
  - `AtFinalizeOverdue` returns at the overdue check, before reaching the guard.
  - A row with a `Finalize` median and some time spent there would return a negative value without the guard. In production this happens, because `rowMedians` times `Finalize` visits.
  - The effect on behaviour is nil today: `runsDue` treats a negative estimate and 0 alike.

Cases I tried against the proposal that did not become findings:

- **Sibling that lands through GitHub:** it never joins, so the caller can wait out the window for it. The summary bullet states this, and such runs in earlier rows were already waited for.
- **Landed run between `Queue.Remove` and its status moving on:** it can look due, but only for about one poll.
- **Resumed `Finalize` run that reads as overdue:** the existing "a resumed run can be missed" text covers it.
- **Halted run, or one back from a fixer:** it is excluded by `Running` being false or by its queue entry.

Tool calls:

1. `grep` for the queue's `Remove`, `Prune` and `joinQueue`: my context did not show the entry lifecycle.
2. `sed` over `finalize_queue.go`, `queue.go` and the end of the landing in `finalize.go`: my context did not show when an entry is written or removed.
