# Remove the unreached gateslot.WithTestCacheOff

`gate-with-test-cache-off-dead` · Note · bug, gate

## Built

`9bcd3c373` removed `internal/gateslot.WithTestCacheOff` from `internal/gateslot/pool.go`, so nothing in this note is left to build.
The upkeep run of 2026-12-01 passes `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` on that commit.

## Seen

The upkeep test `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) failed on `c8da29a65`:
`internal/gateslot.WithTestCacheOff` (`internal/gateslot/pool.go`) was reached by no `main` package.
