The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/sandbox-hub-writes-from-runs/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/configcli.TestDispatchLayers/default_layer_is_written_from_a_run_of_a_hub_that_owns_this_hub_as_a_sandbox:
internal/configcli/configcli_test.go:2167: dispatch = 1; want 0; output: "{\"error\":\"resolve the hub's prime worktree: resolve main worktree: list git worktrees in \\\"/tmp/lym-1000/r1f1i/TestDispatchLayersdefault_layer_is_written_from_a_run_of_a_hub_2333962405/001/wt\\\": dotgit: not a git re...
internal/configcli/configcli_test.go:2173: hub commit ran 0 times; want 1

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
