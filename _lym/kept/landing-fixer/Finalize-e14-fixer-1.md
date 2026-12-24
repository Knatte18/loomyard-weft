verdict: fixed

## Parent changes

## Fixes

- `ac28bd0f0` fixes `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` in `internal/viewcli`, which paired its farm machine with the removed verb `lym gate farm pair`. The test now links a peer and makes one local `lym gate test` call, which writes the farm machine's record. Its assertions are unchanged. The commit also deletes `internal/testkit/sshkit`, which lost its last user. Passed after the change: tier 1 and tier 2 of `internal/viewcli`, and tier 1 of `internal/testkit` and `cmd/lym`, where tier 1 covers tier 0. The whole-tree landing gate was not run.
