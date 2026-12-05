The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/area-enabled-switch/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/areacli.TestAreaCLI/ASupervisedRelayOfNoSupervisorIsRefused:
internal/areacli/cli_test.go:254: the refused relay left the run-process records [d _bolt/], <nil>; want none

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:413: lym config: Long is 2009 bytes; the cap is 2000, so move the long page into the package doc

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
