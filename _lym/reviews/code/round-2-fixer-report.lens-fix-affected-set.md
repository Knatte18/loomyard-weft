```yaml
lens: fix-affected-set
outcome: reported
```

fix-affected-set: I reran the search for the sites that take slots for a budget re-run and the sites that call `checkBudget`. I found no findings.

- F14: The only caller of `rerunOnOwnSlots` is `farmroute.go:159`. `run.go:795` and `farmroute.go:222` re-run inside slots the caller already holds. The two remaining direct `AcquireSlots` calls are `farmchoice.go:271` and `run.go:1014`, which is inside `acquireSlot`; neither belongs to the budget re-run path.
- F15: The non-test `checkBudget` calls are `farmroute.go:159`, `farmroute.go:222` and `run.go:795`. The new row reaches `farmroute.go:159`. `farmroute.go:222`, the call in `rerunAfterFarm`, is still not driven by any test. The review's `fix` asked for the farm-verdict route only, so this is not a finding.

Calls made:
1. `grep` for `rerunOnOwnSlots`, `rerunInSlots` and `.AcquireSlots(` in `internal`.
2. `grep` for `checkBudget(` in `internal`.
