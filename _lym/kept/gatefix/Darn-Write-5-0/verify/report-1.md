The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/friction-handoff-close-window/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:413: lym batten run: Long is 2599 bytes; the cap is 2000, so move the long page into the package doc

github.com/Knatte18/loomyard/internal/battencli.TestWire_EverySeamFilled:
internal/battencli/wire_seams_test.go:341: c.env.Land.FrictionHandOff.Lock.Sleep is nil after wire(); fill it or list it in intentionallyNil with a reason

github.com/Knatte18/loomyard/internal/battencli.TestBattenIntegration_Rows/CommandRows/CommandRows_RunTheBoardDefaultCommandsWithEverySwitchOn:
internal/battencli/lifecycle_integration_test.go:1378: marker of close_window_command = "" (found false); want "batten-command-rows"

github.com/Knatte18/loomyard/internal/battencli.TestBattenIntegration_Rows/FourRowRun/FourRowRun_SeedsChildCommitsAndTearsDown/tapestry:
internal/battencli/lifecycle_integration_test.go:683: Land step = producer "Close-Window" outcome "done" reason ""; want "Land" Done

github.com/Knatte18/loomyard/internal/battencli.TestBattenIntegration_Rows/FourRowRun/FourRowRun_SeedsChildCommitsAndTearsDown/darn:
internal/battencli/lifecycle_integration_test.go:683: Land step = producer "Close-Window" outcome "done" reason ""; want "Land" Done

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
