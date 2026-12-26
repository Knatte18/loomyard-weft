```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed, looking for concrete cases where one is wrong or breaks something else.

**LOW: F6, the `applied.emptyBefore = now` rule in `diskRoot.clean` (`lymnet/farmserve/diskroot.go`), stays in force for as long as the disk root is busy.**
- The condition is `r.settled && orders.emptyBefore.After(r.carried.emptyBefore)`. `carried` is set only by a clean-up with no run on the root at its start or end.
- Case: `empty` is given at T while runs on disk overlap without a gap for several hours. Each hourly clean-up still takes "now" as the order's time.
- So it removes what finished runs wrote or used after T, such as at T+30 min, whenever that is older than one hour before the oldest running grant. Before the change, only what was last used before T went.
- The order therefore keeps emptying the cache hourly until the root is idle once.
- The new docs do not say this. `doc.go` says "also takes what was used after it, up to that clean-up", and the `EmptyBefore` doc says "before the clean-up that empties the root".
- A rule that holds would take "now" only in the clean-up with no run beside it, which is the one that completes the order.

I found no concrete breakage in the other proposals I challenged. One suspected race, a full disk trim (zero `keepSince`) running beside a new grant, does not happen, because the scheduler holds grants on a root while it trims (`scheduler.go:319`).

Tool calls:
1. Searched `lymnet/farmserve/scheduler.go` for trim and grant holding; my context did not include the scheduler.

No throwaway repositories created.
