The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/counter-kind-registry/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns:
internal/gatecli/farmpython_integration_linux_test.go:216: waited 31.7s for 4 heavy-tree units
internal/gatecli/farmpython_integration_linux_test.go:299: wheels in /tmp/lym-1000/r2zez/t-1372136824/ram/deps/uv-lock/wheels after the farm run = [], <nil>; want the sent packages' wheels
internal/gatecli/farmrun_integration_linux_test.go:287: farm server stderr:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
