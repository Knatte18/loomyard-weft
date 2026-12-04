## Batch 01-autonomy-level-names, attempt 1

- Card 5 deletes On; it now lives on stopclass.Level and every .On() caller reaches it through the alias.
- The off pointer line stays exactly " Autonomy is off.".
- renamedAutonomyBooleans is not yet in renamedValues(); card 2 registers it.
- Not listed by card 1 but changed: internal/loomcli/notifystamp_integration_test.go (the fix commit), and line 230 of
  four recordings under internal/testkit/tmuxrec/testdata, which held the old bar word (edited by the card gate's fixer).
- Listed by card 1 but left unchanged, naming no level value: the doc.go of orchengine, orchcli, reedengine and arbiterstop.
- contracts/orchrole/orch-role.md:36 still says an `autonomy:` value other than `false`; card 1 does not target it.
- The card gate runs tier0 only. Tier1 was also run over the packages with edited integration tests; the one failure it
  found is fixed, and loomcli and arbiterstop passed tier1 on the fixed tree. Tier2 and higher were not run.

Reads:
- `internal/stopclass/stopclass.go`: Level, its three constants, Levels, On, ReadStampedLevel and Settle
- `internal/dobbyengine/config.go`: AutonomyLevel alias, its constants, LoadConfig and checkTaskSetting with the beam.autonomy refusal
- `internal/dobbyengine/reinterpret.go`: renamedValues, renamedAutonomyLevels and renamedAutonomyBooleans
- `internal/dobbyengine/state.go`: ReadState, which normalises the stamped tick level
- `internal/arbiterstop/budget.go` lines 20-59: RuleBudget, which compares with AutonomyHalts
- `internal/hubgeom/autonomy.go`: Autonomy, the live read of a worktree's level
- `internal/orchengine/prompt.go` lines 55-75: autonomyLines and WithLaunchFacts
