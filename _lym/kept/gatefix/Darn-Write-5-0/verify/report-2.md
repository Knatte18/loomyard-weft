These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-disk-storage/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:424: lym peer disk-root: Use token "[off|on|<bound-mb>|auto|empty]" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
