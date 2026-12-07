Fixed:
- `internal/beamcli.TestHubIntakeDeps_ReadsTheBoard`: the expected notes lacked their titles. Added each title to the expected values, and named it in the test's comment. No assertion was loosened.

`lym gate test --gate darn-write` passes after the commit.

Left, not in the report and not caused by this edit:
- `lym gate test --tier 1 ./internal/beamcli` had no test failure but exited 1: `tmuxkit` found a `lym loom pusher` process left running from `TestDobby_ReexecsOntoAReplacedBinary`.
