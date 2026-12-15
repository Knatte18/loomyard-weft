The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/lint-pattern-headroom-merge-base/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/loomcli.TestLoomcliTests_StayWithinTheBuilderCallCap:
internal/loomcli/builderbudget_test.go:19: internal/loomcli's tests make 333 fixture builder calls, over the cap of 324; heaviest files: internal/loomcli/parentpush_integration_test.go (39), internal/loomcli/recordsfamily_pairhub_test.go (32), internal/loomcli/landlocally_integration_test.go (28...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
