These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym loom pusher: Long is 2084 bytes; the cap is 2000, so move the long page into the package doc

github.com/Knatte18/loomyard/cmd/lym.TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt:
cmd/lym/treesitterlink_integration_test.go:66: internal/beamcli: its test binary links tree-sitter through github.com/Knatte18/loomyard/internal/beamcli.test -> github.com/Knatte18/loomyard/internal/beamcli -> github.com/Knatte18/loomyard/internal/loomcli -> github.com/Knatte18/loomyard/internal...
cmd/lym/treesitterlink_integration_test.go:66: internal/boardcli: its test binary links tree-sitter through github.com/Knatte18/loomyard/internal/boardcli.test -> github.com/Knatte18/loomyard/internal/boardcli -> github.com/Knatte18/loomyard/internal/beamcli -> github.com/Knatte18/loomyard/inter...
cmd/lym/treesitterlink_integration_test.go:66: internal/boardengine/boardtest: its test binary links tree-sitter through github.com/Knatte18/loomyard/internal/boardengine/boardtest.test -> github.com/Knatte18/loomyard/internal/boardengine/boardtest -> github.com/Knatte18/loomyard/internal/boardc...
cmd/lym/treesitterlink_integration_test.go:66: internal/machinecli: its test binary links tree-sitter through github.com/Knatte18/loomyard/internal/machinecli.test -> github.com/Knatte18/loomyard/internal/machinecli -> github.com/Knatte18/loomyard/internal/beamcli -> github.com/Knatte18/loomyard...

gate test: failed runs: guard tier0 (exit 1), guard tier1 (exit 1); the exit code is guard tier0's
