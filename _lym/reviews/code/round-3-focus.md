---
round: 3
focus:
  - "Ruling arbiter-r1-9d4a99 accepts that a farm run's writes to git-ignored paths are neither copied back nor named, and has that bound stated in three places, each saying that a run on this machine leaves such writes in the worktree. Check internal/gaterun/doc.go (Stray files section), internal/gatecli/farmdoc.go (the copy-back lines) and docs/gate-farm.md (the copy-back paragraph): does each state it, and does the wording agree with what the code does?"
  - "Check _lym/landing/summary.md under `## To check by hand`: do its statements about which tests passed and which were not run match what a passing verify call ran, for TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle and TestFarmWorktreeFlowsOnOneLiveFarm in internal/gatecli?"
---
