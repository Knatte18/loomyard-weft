Fixed `cmd/lym.TestCLIForm_EveryCommand`:
the `Use` line of `lym peer disk-root` in `internal/peercli/cli.go` is now `disk-root [<change>]`,
and the command's `Long` text already names the accepted values.
Committed as `fix: write the disk-root usage line in the command form grammar`.

`lym gate test --gate darn-guards` passes, and `lym gate test --gate darn-write` reports no failed test.
No listed failure is left.

The `darn-write` run says it did not run these `internal/gatecli` tests, which the branch adds or edits (not by this fix):
`TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`, `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`,
`TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`, `TestFarmWorktreeFlowsOnOneLiveFarm`, `TestPeerLinkFlows`.
