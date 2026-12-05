Fixed: every failure in the report, all in the `dobbyengine` tests `TestKnockOffs_OperatorVerdictIsPosted` and `TestKnockOffs_GateAndVerifyStalls`.

The expected Slack posts read `[operator] knock-offtask ...`, with the space after `knock-off` missing.
The production posts (`knockOffHaltLine`, `stallPostLine`) render `[operator] knock-off task ...`, so I corrected the expected strings in `knockoff_test.go` and `runstall_test.go`.
No production code changed and no assertion was loosened.

`lym gate test --gate darn-write` passed in tier1 and tier0 after the fix.

Left: none.
