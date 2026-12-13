The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/cross-hub-depends-on/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym board upsert: Long is 2058 bytes; the cap is 2000, so move the long page into the package doc

github.com/Knatte18/loomyard/internal/boardcli.TestCLI/LabelsMapShapedPrintsFileOrderWithDescriptions:
internal/boardcli/verbs_test.go:1158: types = [[sketch a note whose Discussion was approved and whose decision record is stored, waiting for triage into tasks or a project] [enhancement A new capability] [bug Something broken] [user a step only the operator can take, such as approving a tenter p...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
