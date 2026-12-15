Fixed: every listed `internal/gatecli` failure (`TestRunTierNoTestNotice`, `TestRunTierProcessCap`, `TestRunTierMemoryGuard`, `TestRunTierReadsTheVSTestResultsFile`, `TestRunTierNamesEnvThatDiffersFromTheSession`).

Cause: tier runs now print a "not checked for files it leaves" warning to stderr when the worktree is not a git worktree.
These tests run in a `t.TempDir()` outside any repository, so the warning landed in the stderr they assert on.

Fix: a test helper `runTierUnlisted` in `internal/gatecli/tierrun_test.go` runs the tier without the stray-file check.
The affected tests call it in place of `runTier`.
No assertion was loosened or removed, and no product code changed.

`lym gate test --gate darn-write` after the fix: tier0 vet and guard passed, and the tier1 farm run passed with 0 failures.

Left alone: the gate's note that `TestNextestJUnitContract` skipped on this machine because `cargo` is not on PATH.
It is not on the failure list, and my edits did not cause it.

The worktree is clean and the fix is committed.
