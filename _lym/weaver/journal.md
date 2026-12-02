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
