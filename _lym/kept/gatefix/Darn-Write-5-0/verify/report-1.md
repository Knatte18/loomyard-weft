The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/session-windows-and-env/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/reedengine.TestSelvageIdentifiersConfinedToSelvagePane:
internal/reedengine/selvagepane_enforcement_test.go:61: Selvage-confinement check violated: 3 identifier(s) outside selvagepane.go/state.go carry "selvage" (case-insensitive): [internal/reedengine/ownwindow.go /srv/lf/sjog/tree/internal/reedengine/ownwindow.go:566:62: SelvagePaneID internal/reed...

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym shuttle run: Long is 2060 bytes; the cap is 2000, so move the long page into the package doc

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
