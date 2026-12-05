Fixed, in one commit (`fix: config Long fits its cap; refused relay test compares run-process records before and after`):

- `cmd/lym.TestCLIForm_EveryCommand`: the `lym config` Long page was 2009 bytes because the new `area` hub-wide module lengthened its hub-wide list.
  Dropped "instead" and "the known" in `buildConfigLong` (`internal/configcli/configcli.go`), which brings it under the 2000-byte cap.
- `areacli.TestAreaCLI/ASupervisedRelayOfNoSupervisorIsRefused`: the `_bolt` record came from the new `enableArea` step's config commit, which starts a background push that registers a run-process record.
  It did not come from the refused relay.
  The test now compares the record names before and after the relay and asserts they are unchanged, which still pins that a refused relay registers nothing.

Left, not listed in the report and not caused by my edits:

- `internal/testkit.TestGofmt_ModuleFilesAreFormatted` (guard tier0) fails on `internal/configreg/configreg_test.go:162`.
  The `wantHubWide` line has `||m.Name` with no space after `||`, from the darn writer's commit.
  `lym loom fmt internal/configreg/configreg_test.go` clears it.

I ran `lym gate test --gate darn-write` after the fix.
Tier1 passed with 0 failures, which covers the two listed tests.
The gofmt failure above was the only one left.
