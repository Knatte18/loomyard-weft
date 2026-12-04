```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I found two LOW stale sibling comments and one LOW twin gap, and nothing above LOW.

1. **LOW — `placed` and `placement.choice` still say "last weighing".**
   - `farmchoice.go:316` says "The placement keeps choice, the run's last weighing."
   - `farmchoice.go:39` says "choice is the run's last weighing of the two machines."
   - `chooser.go` says `PlacementRecord.Choice` is "the run's last weighing of the two machines."
   - `runlog.go:159` says "and the last weighing."
   - After the F1 fix, `placeTier` passes `current.record` when a local grant beats a move. That is the weighing that picked the wait the grant came from, not the run's last one.
   - After the F5 fix, `last` holds the last weighing that named a farm, not the latest one.
   - The comments now overstate. `placed` should say it keeps the weighing that placed the run, and `choice` and `PlacementRecord.Choice` should match.

2. **LOW — twin comment at `farmchoice.go:74` was not touched.**
   - It says "A wait on the farm keeps its last weighing while the farm redials, and a wait on this machine stays here."
   - `doc.go:524` repeats it. The two `placeTier` and package-doc lines do not mention the F1 rule (a grant that beats a move keeps its own wait's weighing).
   - They also do not mention the F5 rule (a farm that goes down mid-wait keeps the last weighing of both machines, and the cause says so).
   - `doc.go:518` records only the F5 half, so the two docs disagree on coverage.

3. **LOW — `Placement.Record` doc is silent on the new fields.**
   - Its doc comment says "with the two queues p holds" and `gateslot/doc.go:89` says "with both queues it read."
   - Neither mentions that the record now also carries the waiting machine, the priority and the own-ticket mark.
   - The comments are still true, just incomplete.

Calls made:
1. `grep` over non-test `.md` and `.go` files (excluding `_lym` and `.lym`) for `farm_wait_seconds`, `last weighing`, `local_holders` and `ChoiceRecord`. I ran it to find stale cross-references outside the changed hunks, which my context lacked. It found no docs listing the record's JSON fields.

No throwaway repositories created.
