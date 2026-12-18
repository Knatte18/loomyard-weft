---
dispositions:
  - id: F2
    disposition: fixed
---

## Changes

- F2, commit e124c4cc1: in `intakeText` (`internal/boardengine/beammodes.go`), the third switch case now asks `stopclass.Decide` with one unread place on the root's `beam.autonomy` chain, so a root level that reads while its cell reading does not is decided as the dobby decides it: the operator at full.
  The doc comment of `intakeText` says so.
  In `TestRenderToDisk_ShowsTheHubSettingsRows` (`internal/boardengine/beammodes_test.go`), `IntakeUnderFull` now sets `cells: stopclass.Reading{Level: stopclass.LevelFull, Read: true}` so it still pins the automatic text, and a new row `IntakeUnderFullWithUnreadCells` at full with no cells wants the manual text.
- Red-check: with the `Unread` place removed from the third case, `TestRenderToDisk_ShowsTheHubSettingsRows/IntakeUnderFullWithUnreadCells` failed (the README held the automatic text).
  After the restoring edit, `git diff --stat` showed only the two intended files and the test passed.
- Gate: `lym gate test --guards ./internal/boardengine` passed tier0 and failed two guard tier1 tests outside the change: `internal/battencli` `TestNotifyRunParent_CarriesTheRunsAutonomy` and `internal/tendercli` `TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub`.
  Neither package imports the changed code path; the `internal/boardengine` tests passed.
  I did not run `lym loom lint-comments`: the merge base with the parent tip is not known to this session.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None. F1 and F3 are `decision`-class findings held by the parent, so this report leaves them out.

## Rulings

None reached this round.
