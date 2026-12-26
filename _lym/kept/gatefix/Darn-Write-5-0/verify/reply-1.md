Fixed `TestCommand_CloneFlow/ReconcileLeavesAMissingWarpBindingUnrecorded` (`internal/fabriccli/cli_test.go`), commit `3bfff871c`.

The fault was in the test's setup.
It removed the warp binding and pushed the board, but never pushed the prime's records branch,
so origin held no anchor marker and the second clone was refused as a bootstrap of a non-records repository.
The test now pushes that branch before the dev build joins.
No assertion changed and no product code changed.

`lym gate test --gate darn-write` passes, and `lym loom lint-comments` reports no finding.
Nothing is left unfixed.
