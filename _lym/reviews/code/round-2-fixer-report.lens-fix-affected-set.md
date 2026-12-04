```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, covering whether the round-2 fixes reach every member of each set a finding rests on.

Findings left unchecked: none.

No findings.

- **F11 and F12 (files against the line cap and ratchet):** I compared every production `.go` file over 1000 lines under `internal/` and `cmd/` with its ratchet entry, and none mismatched. The parent's earlier loop also found no file past its entry. `doc.go` is at 1035 and `runlog.go` at 1038, both equal to their entries. The other production files the diff touches are under the cap. I did not run the guard test itself.
- **F13 (summary against the tests and trailers):** The diff's commits carry one `Loosened-Check:` trailer, for the timeout test, and the new Design decisions bullet names it. The rewritten Tests sentences match `TestRunFarmFallsBackAndRerunsLocally`, `TestNotePlacement_LogsTheMachineAndCause` and `TestChooseMachine` as read. The summary leaves `TestPlaced_…` and `TestPlacementRecord_…` unnamed, but no sentence in it is made false by that. The statements that `doc.go` keeps its ratcheted length and that the `runlog.go` entry matches its new length both hold now.

Tool calls:
- Read the guard's source and compared over-cap file lengths with their ratchet entries; my context had only a one-directional check and not the guard's rules.
- Listed the diff stat, added test functions and `Loosened-Check:` trailers from the merge base to HEAD; my context had only the latest commits and one trailer.

I created no throwaway repositories.
