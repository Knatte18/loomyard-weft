Fixed: `TestAgentPolicyLag/AChangedValueNamesItsKey` in `internal/tenting`.

The test replaced the first `local_tcp: allow` in the shipped policy, which is in a comment, so no value changed.
The replacement now targets the `network.local_tcp` setting.
The assertion is unchanged, and no product code changed.

`lym gate test --gate darn-write` passes after the commit.
The farm skipped 5 tests for a missing host capability, and all of them ran on this machine.

No failure is left.
