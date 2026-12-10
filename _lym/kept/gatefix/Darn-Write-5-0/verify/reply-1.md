# Gate fix reply

Fixed `TestSmokeSuite_EveryRealClaudeSpawnPinsTheModel` (`internal/shuttlecli/modelpin_test.go`).
Commit `affac841f` added `smoke_cachettl_test.go` with one new real-claude spawn site, which threads `smokeClaudeModel`.
The guard's `wantSpawnSiteCount` was not raised with it; commit `64a578d87` raises it from 15 to 16.

`lym gate test --gate darn-write` now passes: tier1 and tier0 report no failures.
No failures were left, and the worktree is clean.
