The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/beamcli.TestHubLandDeps_Flow/ReadyReads:
internal/beamcli/deps_integration_test.go:133: ParentUnmerged(b) = true, <nil> for a beam holding the parent's tip; want false

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym beam ready: Long is 2120 bytes; the cap is 2000, so move the long page into the package doc

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
