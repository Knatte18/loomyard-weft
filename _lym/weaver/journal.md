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

## Batch 02-autonomy-level-migration, attempt 1

Card 2 is committed and its card gate passed; tier1 of internal/hubreconcile passed too (41 tests).
The card gate's cold fixer also edited internal/configreg/configreg_test.go (the registration-order lists now hold the two new IDs) and rewrapped comments.
TestEnsure_StaleWalk no longer holds an `unattended` fixture: the walk moves a hub file's per-task autonomy into the prime's own beam.yaml,
so the hub base file cannot be asserted after a walk; the test reads the moved `halts` in the prime's beam.yaml instead, and the prime gains two commits (the move, then its reconcile).
The board's board.json and rendered files stay dirty after a walk that carries run_settings, so that test judges the board by assertConfigDirClean.
Later cards that touch the hub's fixture hub: its board tracks the two new markers, which the test removes with git rm to make them pending.

Reads:
- `internal/dobbyengine/reinterpret.go`: renamedValues, renamedAutonomyBooleans, renamedText, carryAutonomyRenames, ReinterpretAutonomyLevels and the profile reinterpretation
- `internal/hubreconcile/reinterpret.go`: carryAutonomyFull and carryAutonomyLevels, the once-per-machine carries behind carriedMarker
- `internal/hubreconcile/ensure_integration_test.go` lines 424-640: TestEnsure_StaleWalk, the one walk over a stale hub with every kind of change

## Batch 03-settlement-action-table, attempt 1

Card 3 is committed and its card gate passed (tier0 card and guard).
The action rows live in the new internal/stopclass/actions.go; Verdict and its three new constants stay in stopclass.go.
actionRow keeps one verdict field per level (off, halts, full) and Decide switches on the level, so a caller never indexes by level order.
A row's text holds %s placeholders for its keys in key order; the rows that name a setting (discussion, raddle-proposal, drift-judge)
carry the key both in keys and in settingKey, and their text ends "; %s decides at the level off".
No accessor returns a row's text or keys yet: card 7's RenderActions needs one added to actions.go.
The cold fixer rewrapped two comments in actions.go.

Reads:
- `internal/stopclass/stopclass.go`: Class, Level, Levels, ReadStampedLevel, Verdict and Settle with the stop class table
- `internal/stopclass/export_test.go`: TableClasses and now TableActions, the test-only views of the tables
- `internal/stopclass/actions.go`: Action and SettingKey constants, actionRow, actionOrder, actionTable, Actions and Decide
