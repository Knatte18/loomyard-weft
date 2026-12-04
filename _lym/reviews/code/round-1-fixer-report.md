---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed whole-board check with only board.json excluded fails on the board's untracked rendered files (.board-rendered.json, README.md, board-data.js, board.html, project-root.md), which the board's own sync owns. The fix judges every tracked path but board.json and keeps the config-dir check, which also sees untracked files there. The proposal to make the walk commit the dirt was not needed: the dirt is the untracked rendered files. The commit-message trailer is outside the write surface."
  - id: F4
    disposition: fixed
---

## Changes

- F1: deleted `Actions` from `internal/stopclass/actions.go`, added it to `internal/stopclass/export_test.go` as `slices.Clone(actionOrder)`, and reworded `RenderActions`'s doc comment.
  `lym gate test ./internal/stopclass` passed.
- F2: `advanceTriage` in `internal/dobbyengine/triage.go` clears the seen and due-listed entries of every note whose chain read when it is the first triage; an unread note keeps its entries.
  `LineOwed` is left alone: `postTriage` clears it at the first tick, which has no fresh note after the hold.
  The `oldTriageRecord` seen set in `internal/dobbyengine/intake_test.go` now names `before-upgrade`, a note that stays on the board.
  Red-checked: with the clearing removed, `TestTriageStep_ListsCoveredNotesByCadenceAndLevel/ARecordOfAnOlderBuildCountsAsNoTriageYet` failed (`held []`, `seen [before-upgrade]`); restored, it passes.
- F3: added `assertBoardTrackedCleanBut` to `internal/hubreconcile/ensure_integration_test.go`, which runs `git status --porcelain --untracked-files=no` over the board excluding `board.json`.
  `TestEnsure_StaleWalk` calls it and keeps `assertConfigDirClean`.
  The commit that narrowed the check, 9e60933e8, still has no `Loosened-Check` trailer; its message is outside the write surface, so the parent may accept the gap.
  The test passed at tier2.
  The tracked-path check was not red-checked against a broken walk: it only ever fails on tracked dirt outside `board.json`, which no change to the walk code here produces.
- F4: renamed `autonomyOnCondition` to `autonomyHaltsCondition` in `internal/reedengine/bar.go`, at its declaration, comment and three uses.
  `lym gate test ./internal/reedengine` passed.

## Self-check

- fix-code-correctness, LOW: the tracked-only board check misses untracked files in the config dir. Fixed as proposed (kept `assertConfigDirClean`).
- fix-proposal, MEDIUM: same finding as above, merged. Fixed as proposed.
- fix-proposal, LOW: clearing the seen sets wholesale re-lists a note whose chain was unread at the first tick. Fixed as proposed (clear only notes whose chain read).
- fix-consistency: no findings.
- fix-affected-set: no findings; F3's set was left unchecked by that lens, and I searched `assertConfigDirClean`'s callers myself: its other callers are unchanged.

## Disputed

None.

## Deferred

None.

## Rulings

None.
