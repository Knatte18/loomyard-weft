Fixed: `internal/viewcli.TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds`.

Cause: `lym gate farm pair` refuses on a machine that has not joined, which the plan intends,
and the test paired from an empty state directory.
`pairFarmMachine` now writes a joined sender record that links the farm machine as its peer before it pairs.
No assertion changed, and no product code changed.

`lym gate test --tier tier1 ./internal/viewcli`: 23 passed, 0 failed, 0 skipped.
Nothing left unfixed.
