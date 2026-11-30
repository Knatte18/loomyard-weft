# Remove the unreached gateslot.WithTestCacheOff

`gate-with-test-cache-off-dead` · Note · bug, gate

The upkeep test `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) fails on `c8da29a65`:
`internal/gateslot.WithTestCacheOff` (`internal/gateslot/pool.go`) is reached by no `main` package.

`tier-result-cache-back` moved the tier run to `gateslot.TierEnv`; by a grep, only `internal/gateslot/pool_test.go` still calls the function.

Remove the function and the test rows that test only it, or give it its first caller.
