# Fast tests for the farm integration tests of internal/gatecli

`ts-gatecli-farm` · Task · enhancement, gate, farm, testkit · starting · Worktree-Create

Depends on: [`ts-gatecli-nonfarm`](design-ts-gatecli-nonfarm.md)

## What was seen

After `ts-gatecli` moved the farm decisions into `internal/farmcore` and `ts-gatecli-nonfarm` did the same for the rest,
`internal/gatecli` still takes about 64-103 s at tier2, against targets of 20 s at tier1 and 30 s at tier2.
The farm integration tests (`farm*_integration_linux_test.go`) take most of that time:
they start live farms, build lym, and run real tier runs, the .NET and Python ones included.

## Work

- Find where the farm integration tests spend their time: per test, rig setup against the run itself.
- Cut it: share one live farm and one built lym across the tests where the rig allows,
  move any decision still asserted through a live farm into `farmcore` tier0 rows,
  and keep only a few broad tests for what a live farm alone shows.
- Measure on the final commit with `lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`,
  two runs per tier, against the base, and give both in the change description.
