The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/teardown-readonly-scratch/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestMutationRecord_FabricengineProductionSource:
cmd/lym/destructiveguard_test.go:266: internal/fabricengine/destroy.go: executor removeWorktreeLeftover does not declare a leading `rec *Mutations` parameter (expected to find "func removeWorktreeLeftover(rec *Mutations, ") — every executor in destroy.go must take a recorder per the mutation r...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
