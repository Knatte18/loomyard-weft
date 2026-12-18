These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/gate-package-rat-followup-6a6f0c/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/internal/pattern.TestOverview_RealFilePassesCheck:
internal/pattern/overview_test.go:36: long-line PATTERN-test-speed (line 77): entry rule text is 283 characters, over the 280 cap

github.com/Knatte18/loomyard/cmd/lym.TestTierPurity_UntaggedTestsSpawnNothing:
cmd/lym/tierpurity_test.go:137: `PATTERN-test-speed` violated:
internal/dobbyengine/loop_test.go: contains a literal time.Sleep(...) of >= 1s in a tier0 test file (/home/knatte/Code/loomyard-LYMHUB/gate-package-rat-followup-6a6f0c/internal/dobbyengine/loop_test.go:734:3 (duration argument could not be resolved to a known constant)) — move it to a tier1 te...

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
