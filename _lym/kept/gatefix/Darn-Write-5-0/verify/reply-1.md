Fixed `TestFarmPair` (`internal/gatecli/pair_integration_linux_test.go`).
Its root-destination check ran the host's real `ssh -G`, which refused the host's system ssh config on its permissions.
The call now runs under the isolated `ssh` the test's other calls use, which ignores the host's config files.
Committed as `fix: run the root-destination refusal check under the isolated ssh`.

`lym gate test --gate darn-write` passed afterwards, tier1 and tier0 both with no failures.
Nothing left unfixed.
