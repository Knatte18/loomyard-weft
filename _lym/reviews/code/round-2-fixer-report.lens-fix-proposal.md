```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (F12 and F5).

**MEDIUM**: `_lym/landing/summary.md`, the new **Remaining solo landings** bullet (F5's proposal). "Three paths still land one run alone while others may wait" states a complete list that the code does not bear out.
- `decideLead` returns `leads: action == queueLead` for a run with no fixer change. A `queueAlone` run (failed outcome) therefore lands alone, and so does a `queueMergeFirst` run (conflict outcome), whose action fails `mayLead`.
- `internal/landingshed/doc.go` says the same: "A failed run merges, gates and lands alone under the lock", and "A run with a conflict frees the lock and merges unlocked before it lands alone."
- A given-up batch also leaves the leader to land alone (`batchStepGiveUp`: "gives up the batch, and the leader lands alone").
- The bullet should drop the "Three paths" tally and not claim these are the only ones. For example, it can call them the accepted exceptions for a run that could otherwise lead a batch.

**F12**: I found no case where the proposal as carried out is wrong. I checked these:
- A dropped pre-verify after a real fixer turn still has an unjudged fixer change, so the run lands alone and is gated under the lock. A refusal there still halts.
- A spent attempt record is left as it is.
- A run that a batch landed during the refused gate still finishes its landing.
- The locked gate never sees `preVerifying` or `preVerifyDropped` left set.

Tool calls: none; my context held everything the lens needed.
