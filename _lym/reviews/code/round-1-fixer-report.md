---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1 (commit 868ed560e): the step in `internal/ideengine/spawn_scenario_integration_test.go` is now "spawn skips a tracked .vscode on the pair the beam steps left". The `checkSkipsTrackedVSCode` doc says that off the prime the pair is a marked beam with its origin record removed, so Spawn reads it as a task and launches its bare anchor folder.
- F2 (commit 868ed560e): `SubdirectoryAnchor` runs whatever `RepoRootAnchor` returns, and the `--reset` clone check runs before the first gated step of `TestFabricVerbsRegenerateTheWorkspaceFiles`. The doc line and `_lym/landing/summary.md` say it is the first step.
- Self-check (commit 02c8c4ff9): the "a failed step ends the test" doc sentence, and its twin in the summary's design decisions, are limited to the steps on the shared hub.

Red-check of the two moved checks, on 868ed560e with both breaks in place at once; both ran and failed, and `git diff` was empty after the restore:

- `TestSpawnScenario/SubdirectoryAnchor/task_at_its_own_anchor_is_seeded_and_opened_there`: `OpenTask` changed to use the caller's anchor failed it on the launched path.
- `TestFabricVerbsRegenerateTheWorkspaceFiles/CloneResetCountsOnlyTheEditorFilesTheBuilderDoesNotName`: `IgnoredPathIsWork` changed to ignore the written paths failed it on both `--reset` assertions that name the builder's files.

Gates: `lym gate test --tier tier1 ./internal/ideengine` passed 59 of 59 on the F1 and F2 changes, before a comment-only rewording. `lym gate test --guards ./internal/ideengine` passed before each commit.

## Self-check

- fix-code-correctness, LOW, "a failed step ends the test" is false for the moved first step: fixed.
- fix-code-consistency, LOW, the same sentence and its twin in the summary: fixed, merged with the above.
- fix-proposal, LOW, the same sentence and its twin in the summary: fixed, merged with the above.

## Disputed

## Deferred

## Handed to the parent

## Rulings
