These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestSpawnObservability_ProductionSpawnsAreLogged:
cmd/lym/spawnobservability_test.go:152: stale allowlist entry "cmd/testtiming/redundancy.go" matched nothing; remove it

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
