```yaml
lens: fix-proposal
outcome: reported
```

My task: challenge the review proposals the fix carried out, looking for a concrete case where each is wrong or breaks something. I found two LOW points and nothing BLOCKING or MEDIUM.

**LOW: F3, `enterQueueOutOfBatches` in `internal/landingshed/finalize_stand.go`. A cancelled pull-request run now leaves a queue entry behind for good.**
- The review asked for the cancel path to be checked first. The only removal I saw is `Queue.Remove` in `pushParent`, at Done, and `Prune` keeps any entry that has an outcome.
- Before this change a pull-request landing wrote no entry, so it left nothing.
- A later run of the same slug inherits the failed outcome, commit and `JoinedAt` through `Store.Join`, so it lands alone and never batches.
- `runsDue` also never waits for it, because an entry stands under its slug.
- A cancelled run that had gone through the fixer path already leaves the same kind of entry. F3 extends that to pull-request landings. The fixer-report should say so rather than leave the review's "unverified" open.

**LOW: F2's carry, the halt texts in `internal/landingshed/finalize_judge.go`. A halt can name an empty range as the fixer's commits.**
- When the fixer committed only before the parent merge, the rebase leaves `Baseline == head`. This is the new "change over the caps that left the gate failing" row.
- `haltReviewCapped` then prints `fixer commits: f1..f1`.
- The `HaltFixReviewChanged` way forward says to restore "to the fixer's commits f1..f1".
- `fixaccept.go` writes "change since f1".
- The capped halt still names the real range inside `capReason`. The changed-branch halt and the acceptance text do not name it at all.

**Checked, with no finding**
- F4: the lock store does pass over a covered run (`parentlock/store.go`, `tryAcquire`), so resetting `stood` cannot spin.
- F3: the batch-full count and the pre-verify queue reads ignore an entry with a failed outcome.
- F6 to F11: no breakage found.

Throwaway repositories created: none.

Tool calls, and why my context lacked each:
1. Grep of `parentlock` and the pause seams: the lock store was never read, and F4's "no spin" claim rests on it.
2. Grep of the queue reads in `finalize_gather.go` and `finalize_preverify.go`: neither file was in context, and F3 adds a new entry they could read.
3. Read of the covered-run logic and `queueHoldsFullBatch`/`runsDue`: the first grep showed only the call lines.
