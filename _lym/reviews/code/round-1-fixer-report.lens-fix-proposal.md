```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (lens fix-proposal).

**LOW**: `_lym/landing/summary.md`, "The hub-wide clear time goes", the added sentence "While such a binary runs, or after a revert, that field counts from a stale time."
- **Summary:** after a revert the staleness is not lasting, and the sentence does not say it ends.
- **Evidence:** the pre-change `Update` (`git show 54b780b01:internal/pushledger/ledger.go`) returns early only on `owedBefore && anyOwed(entries)`. Every other write sets `clear.json` to `now`, including one that leaves no entry owed and one that takes the hub from none owed to one. A reverted binary's field is therefore stale only until its first such write. If something is owed at the revert, that is when the hub next has nothing owed, which on a busy hub may be a long time.
- **Also affects the F2 premise:** the review's "writes the file only when the hub goes from nothing owed to something owed" is incomplete in the same way. `one-way` still holds, because the format spec names a record another binary reads.

I found no case against the F1 or F3 proposals. For F1, landings left standing after a landed push remain owed in the ledger, so dating from them agrees with the sync field.

I created no throwaway repositories.

Tool calls:
1. `git show` of the pre-change `syncstatus.go` and `ledger.go`: my context lacked the old code that reads and writes `clear.json`.
2. `grep` of `internal/runpusher/run.go` (`pushUntilLevel`, `recordAttempt`): my context held only matching lines, not how landings stay after a landed push.
