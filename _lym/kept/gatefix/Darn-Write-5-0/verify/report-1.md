The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/rewrite-command/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym rewrite check: invocable command carries no audience
cmd/lym/clitree_test.go:415: lym rewrite divide: invocable command carries no audience; Use token "<short|long|doc>" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
