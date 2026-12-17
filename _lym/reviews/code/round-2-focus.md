---
round: 2
focus:
  - "internal/gatecli/farmssh.go, farmKeeperCommand and step 7's stop filter in farmSetupScript: how is the WSL hold command declared, does a rerun of the setup script find and stop an earlier keeper so that one keeper runs, and does TestRenderFarmSetupScript still check what it says?"
  - "internal/gatecli/pair.go, the default branch of runFarmPair: is the printed message true both for a farm machine set up by the earlier script (keeper window, no scheduled task) and for one set up by the present script, and does the operator learn when the script must run again (compare docs/overview.md)?"
  - "internal/gatecli/farmssh.go, the error handling in farmKeeperCommand: where can an operator read a failure of the keeper running as a non-interactive scheduled task, and do docs/gate-farm.md and _lym/landing/summary.md say the same as the code?"
  - "internal/gatecli/farmssh.go, step 7 of farmSetupScript: if Register-ScheduledTask throws on a machine that already has a keeper, what is left holding WSL up, and do the step's rem lines and the farmSetupScript doc comment describe the order the step runs in?"
  - "The claim that the farm comes back after a reboot with no one logged on (docs/gate-farm.md, the comments in farmdoc.go and internal/gatecli/farmssh.go, the script's rem and Ready lines, _lym/landing/summary.md): what establishes it, does each text claim no more than that, and does the decision record hold a ruling on it?"
---
