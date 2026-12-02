## Batch 01-yamlengine-area-moves, attempt 1

Cards 1 to 3 are committed and the batch gate passed.
A gate run's comment fixer reworded comments in the yamlengine and configengine files, with no code change.
Card 3 left the old template name in prose and test messages (`tapestry.yaml` in `internal/configcli/configcli_test.go`,
`internal/seatengine/engine_test.go`, `internal/loomcli/wiring.go` and `contracts/specs/llm-model-spec.md`), which Card 4 and Card 5 own.
`configengine.Spec.MovedAway` and `CrossMoves` default to empty; `configengine.MovedAwayName` answers the longest covering key.
`yamlengine.MoveBetween` returns `to` byte for byte when no leaf lands, so a header-only base file stays as it was.

Reads:
- `internal/yamlengine/move.go` lines 34-130: MoveKeys, whose per-entry rules MoveBetween repeats across two documents.
- `internal/configengine/layers.go` lines 240-340: MovedKeyIn, movedKeyError, refuseMovedKey and ValidateLocal.
- `internal/configengine/set.go` lines 58-75: The moved-key refusal loop in Set.
- `internal/configengine/layers_test.go` lines 619-751: TestValidateLocal's table and runner.

## Batch 04-jacquard-motif-modules, attempt 2

Card 4 was committed by attempt 1 (bf248ed71); attempt 2 only aligned TestLoadConfig_WarnsOfADiscussionBlockInLoom
and the local discussion-block refusal row with the card, in a (fix) commit. Card gate tier0 green.
Go identifiers keep their Tapestry* names; module names come from loomengine.JacquardModule and MotifModule.
LoadConfig fills Config.Discussion from LoadMotifConfig, so every loom.yaml test helper (seedLoomConfig and
its kin) also seeds motif.yaml from MotifConfigTemplate when absent.
configengine's warnUnknownKeys names a discussion block in a worktree loom.yaml leaf by leaf, as loom.discussion.<leaf>.
Old-name hits left in internal/ are recipe names, arbitrary-key fixtures and move-line expectations, which stay.
Not checked: that TestSpecFor_FillsRunIdentityForSelf's discussion row fails with loomReviewBudget's motif fallback removed.

Reads:
- `internal/loomengine/motif.go`: motif module: template, MotifConfig, spec, LoadMotifConfig, motifMovedKeys and motifCrossMoves
- `internal/loomengine/config_test.go` lines 33-75: seedLoomConfig, seedMotifConfig and seedConfigsWith test helpers
- `internal/loomengine/config_test.go` lines 834-1000: TestLoadConfig_Refuses rows, including the per-layer moved-key and motif refusals
- `internal/configengine/config.go` lines 335-367: warnUnknownKeys, the per-layer unknown-key warning and its reconcile way forward
- `internal/configreg/runsettings.go`: crossMoveTable, MoveSettings and MoveRunSettings with the cross-module pass

## Batch 05-jacquard-motif-prose, attempt 1

Card 5 renamed every tapestry.<key> and loom.discussion.<key> in the stencil, spec, orch-role, overview and glossary prose.
A grep for tapestry.<key>, loom.discussion, tapestry.yaml and config tapestry over those files now finds nothing.
In docs/overview.md the loom.yaml paragraph now says motif.yaml holds the Discussion keys, and per-segment Code and Discussion keys are named separately.
The card gate passed: tier0 card tests and guard tests green.

Reads:
- `docs/overview.md` lines 1555-1705: the loom, jacquard and motif config key prose, and the Discussion and plan producer descriptions

## Batch 06-configreg-old-names, attempt 1

Cards 6, 10 and 9 are committed and the batch gate (tier0 cards and guards) passed.
TestEnsure_MovesKeysAcrossModules (tier1) is NOT green: the cross-module pass of Card 7 (configsync) is not in the tree yet,
so a run of it fails on the unmoved values.
It compiles and runs; re-run it with lym gate test --tier 1 ./internal/hubreconcile -- TestEnsure_MovesKeysAcrossModules after Card 7 lands,
and expect to adjust its mail and file-state assertions to what the pass reports.
The test asserts the board by its config dir alone, since the run_settings carry leaves board.json and the rendered files uncommitted.
configreg.RetiredModules, CheckModuleName and CheckWrite exist for Card 8 (lym config tapestry refusal, lym config profiles --set).
snapshotConfig covers each CrossMoves module's config and local file, which includes every retired module, so it does not call RetiredModules.
TestPrepareRunSettings keeps its wantNoWayForward field though no row sets it now.

Reads:
- `internal/configreg/runsettings.go`: PrepareRunSettings, refuseMovedKeys, refuseMovedAcross, RetiredModules, movedAcrossName, checkProfiles and checkProfilesWrite
- `internal/hubreconcile/walk.go` lines 248-322: reconcileHubWide, whose commit list now drops duplicates
- `internal/hubreconcile/walk.go` lines 599-660: snapshotConfig and restoreConfig
- `internal/hubreconcile/ensure_integration_test.go` lines 1352-1441: TestEnsure_MovesOldConfigKeysAndMailsTheMoves, the model for the cross-module walk test
- `internal/battencli/runsettings.go`: prepareRunSettings, which now moves the task's settings and the profile block in memory

## Batch 07-configsync-cross-pass, attempt 1

Card 7 is committed and its card gate passed (tier0 card and guard tests).
The pass lives in the new internal/configsync/crossmove.go; ReconcileAll, ReconcileHubWideAt and the two per-file helpers read through pendingFiles.
crossLayer carries a fourth field, RemoveRetiredStubs, which ReconcileHubWideAt sets from HubWideOptions; Card 8's reconcileDefaultLayer only sets the option.
A retired module's file is stubbed only at the hub base layer (crossLayer.Layer == LayerDefault); a standalone worktree base file is removed.
Moved lines sit on the old file's Result (Module is the old module, tapestry included); the new file's Result has none.
Re-run TestEnsure_MovesKeysAcrossModules (tier1, hubreconcile) now that the pass is in the tree, and expect to adjust its mail and file-state assertions.

Reads:
- `internal/configsync/configsync.go` lines 211-392: ReconcileAll, moveOldKeys, reconcileBaseWorktreeFile and reconcileSparseFile.
- `internal/configsync/configsync.go` lines 471-684: ReconcileHubWideAt.
- `internal/yamlengine/move.go` lines 132-274: AreaLeafMoves and MoveBetween.
- `internal/configreg/runsettings.go` lines 150-167: RetiredModules.

## Batch 08-configcli-old-names, attempt 1

Card 8 is committed; the card gate (tier0 card and guard tests) passed, and tier1 TestConfigOverRealHub passed with both new subtests.
checkModuleWrite in configcli.go runs a module's CheckWrite when set and CheckLoad otherwise; setChecked and checkHubModule use it.
refuseMovedAwayEdit lives in hubwide.go; editOne's worktree path snapshots and rolls back, copyStagedToHub wraps the refusal in errHubFileLoad.
A gate run's comment fixer split three over-long comment lines in doc.go and hubwide.go, with no code change.
The gate filter after -- takes go test flags: -- -run TestName, not a bare name.

Reads:
- `internal/configcli/configcli.go` lines 135-190: editOne, whose worktree-layer path now snapshots the file and refuses a moved-away key after the save
- `internal/configcli/hubwide.go` lines 350-540: refuseDefaultDeniedEdit, checkHubModule, copyStagedToHub and hubFileLoadRefusal, beside the new refuseMovedAwayEdit
- `internal/configcli/configcli_test.go` lines 769-1304: TestDispatchHubWideBoard rows and runner, with assertSaveRefused for refused editor saves
- `internal/configcli/configcli_integration_test.go` lines 569-652: the last subtests of TestConfigOverRealHub, where the old-name reconcile subtests were appended
