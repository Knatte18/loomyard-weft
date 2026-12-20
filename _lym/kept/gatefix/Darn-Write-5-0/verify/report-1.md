These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/test-fold-runpusher/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain:
cmd/lym/testonlycode_linux_test.go:123: loading the main packages reported errors; see the lines above

gate test: failed runs: guard tier1 (exit 1); the exit code is guard tier1's
