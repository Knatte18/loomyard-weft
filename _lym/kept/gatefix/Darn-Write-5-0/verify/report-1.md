These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-bolt-git-via-broker/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/internal/pattern.TestOverview_RealFilePassesCheck:
internal/pattern/overview_test.go:36: long-line PATTERN-strand-broker (line 69): entry rule text is 284 characters, over the 280 cap

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
