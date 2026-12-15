No fix made. I left the one failure the report lists.

## Left: `internal/viewcli` `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds`

- The report's only failure is `farm_linux_integration_test.go:261`: the `farm` outcome ended with an empty `Refusal`.
- The change does not touch `internal/viewcli`, `gateslot`, `hubview`, `fabricengine` or `configengine`. The package's last commit predates it.
- I re-ran the test through `lym gate test ./internal/viewcli --tier 1 -- -run TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds -count=3`. All 3 runs passed on the farm machine.
- The test holds the board lock, posts the `farm` switch, then makes the gate file unreadable before it releases the lock.
  It expects a refusal. The child can read the gate file before the chmod lands, so under load the switch succeeds.
  That makes the failure a timing race in the test, not a fault in the change.
- Fixing it means changing the test's intended assertion or synchronization. That is outside what I may change, so I left it.
- I made no commits. The worktree is clean.
