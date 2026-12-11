```yaml
lens: fix-code-correctness
outcome: reported
```

fix-code-correctness lens: checked whether the F13 stencil change states behaviour the code actually has.

**[MEDIUM] The changed knock-off conditions read the wrong worktree's level**

- **Changed text:**
  - `contracts/stencils/autonomy/autonomy-kind-run-notice.md` items 1 and 3: "where the adopt row of the table `lym beam autonomy` prints reads `operator` at the level it prints" and "where the cancel row of that table reads `operator` at that level".
  - `contracts/stencils/autonomy/autonomy-kind-chase.md` line 6: "…reads `operator` at the level it prints."
- **Summary:** The new conditions say to use the level that `lym beam autonomy` prints. That command prints the level of the worktree it is run from, which is the orch's own worktree. The notice or chase is about another run, whose level can be different. At `full`, a run still at `halts` (or the reverse) gets the wrong class: the orch either takes an adopt or cancel that the run's level keeps for the operator, or relays one that the level gives it.
- **Evidence:**
  - `internal/beamcli/cli.go:896-919`: `runVerb` passes `location.WorktreeName` (the current worktree) as `acting`.
  - `internal/beamcli/autonomytable.go:62-65`: `readAutonomy` reads `hubgeom.AutonomyWithRefusal(prime, acting)`, the caller's level. The verb takes no worktree argument (`cobra.NoArgs`).
  - `internal/autonomyengine/item.go:12`: "the level comes from the item's run".
  - `internal/autonomyengine/forward.go:21`: each notice carries the run's autonomy level as a trailing stamp (`StampSeparator`).
- **Suggested change:** take the table's rows from `lym beam autonomy`, but read the cell at the run's level, the one the notice's trailing stamp names, not "the level it prints".

No throwaway repositories created.

Tool calls:
1. Grepped `internal/autonomyengine/item.go` and the `beamcli` autonomy files to find what `lym beam autonomy` prints and how the stencils are used; my context had neither.
2. Read `autonomytable.go:30-72` and grepped the `overview.md` rows, to see which level the verb prints.
3. Read `runVerb` in `cli.go` and grepped `autonomyengine` for the level, to confirm `acting` is the caller's worktree and that notices carry the run's level.
