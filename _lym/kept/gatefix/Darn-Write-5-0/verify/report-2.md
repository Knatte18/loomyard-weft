The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/budget-finding-farm-draining/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestFarmFlowsOnOneLiveFarm/FallsBackAndRerunsLocally/a_farm_run_over_the_package_budget_whose_re-run_the_farm_refuses,_re-run_on_this_machine_within_it:
internal/gatecli/farmrun_integration_linux_test.go:719: observer heard 1 starts and the ends ["failed"]; want one start and the last record's end
internal/gatecli/farmrun_integration_linux_test.go:719: record 0 = {Worktree:/srv/lf/tbg3/tmp/lym-999/rx3lm/f-3216682243/container/warp-bare-LYMHUB/warp-bare Slug: TierList:[] GateKey: Tier:6 Command:elapsed=5; if [ "$(pwd -P)" = "$(cd '/srv/lf/tbg3/tmp/lym-999/rx3lm/f-3216682243/container/warp-...
s:[] Failures:[] CallID:farm Abandoned:false RunnerCrash: ToolchainCrash:false MemoryPressure:false GuardKills:[] Rerun:false BudgetFindings:[] BudgetNotices:[{Package:github.com/Knatte18/loomyard/pkg Kind:rerun-under Seconds:5 Host:septim RerunSeconds:0.5 RerunHost:septim BudgetSec:1 Exempt:fal...

github.com/Knatte18/loomyard/internal/farmserve.TestHandoff/ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun:
internal/farmserve/handoff_integration_linux_test.go:96: the farm server did not exit
internal/farmserve/farmkit.go:280: farm server stderr:

github.com/Knatte18/loomyard/internal/farmserve.TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen:
internal/farmserve/update_integration_linux_test.go:289: the farm server did not exit
internal/farmserve/update_integration_linux_test.go:88: farm server stderr:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
