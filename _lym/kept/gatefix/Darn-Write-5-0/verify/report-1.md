These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/autorun-files-read-only-policy/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestTierPurity_UntaggedTestsSpawnNothing:
cmd/lym/tierpurity_test.go:128: `PATTERN-test-speed` violated:
internal/tenting/agentpolicy_test.go: contains banned token "exec.Command" in a tier0 test file — make the spawning tests tier1 or higher with tiergate.Require in a file of their own, or add an allowedSpawners entry in cmd/lym/tierpurity_test.go with a reason

github.com/Knatte18/loomyard/cmd/lym.TestTierTags_OneTierPerTestFile:
cmd/lym/tiertags_test.go:35: `PATTERN-test-speed` violated:
internal/tenting/agentpolicy_test.go: its test functions name tier0 and tier1; keep one tier per file and move the others to a file of their own

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
