---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

F2 and F6 are `decision`-class findings held by the parent, so this report leaves them out.

## Changes

- F1, `internal/hubreconcile/walk.go`: `carryMovedRunSettings` no longer returns early when the account letter list does not read and entry carries exist.
  It warns, sets `letters` to nil and `holdNumbers` to true, runs the carries, and reports skipped so a later walk renames the account numbers.
  With no carries it returns early as before.
  The new `TestCarryMovedRunSettings_EntryCarriesRunWhenTheAccountLetterListDoesNotRead` in `carry_test.go` writes a non-list `account_letters` and checks the carry dropped the value.
  Red-checked: with the early return forced, the test fails with `run_settings` still holding `drift`.
- F3, `internal/boardengine/beammodes.go`: `intakeText` decides from `RootCells` with its overrides when `RootCells.Read` holds, and its doc comment says so.
  New row `IntakeUnderFullWithAnOperatorOverride` in `TestRenderToDisk_ShowsTheHubSettingsRows`; the test reader now always sets `RootCells`.
  Red-checked: with the new case disabled, the row fails, since the README shows automatic intake.
- F4, `internal/beamcli/dobbyintake.go`: `autonomyCellsReader` returns one `stopclass.UnreadPlace` naming the autonomy chain when `reading.Read` is false.
  The subject wording moved into `autonomySubject`, which `autonomyReader` shares.
  No test added: no existing test drives this reader, and the case did not break before.
- F5, `internal/dobbyengine/autonomyfold.go`: a folded-row cell whose verdict is outside `verdictStrictness` goes with a "since its row is gone" line and is not merged into `note-to-task`.
  New row in `TestReinterpretAutonomyTwoLevels`.
  Red-checked: with the guard disabled, the row fails on the rewrote line and on `note-to-task@full` holding `lym`.
  After the self-check, `stricterVerdict` lost its now-unreachable unranked branch.
- F7, `internal/driftengine/template.yaml`: the `judge_ask_parent` run_settings example sets `false`.
- F8: the triage stencil header comment and `docs/overview.md` now name the settlement table's rows.
  After the self-check, the Go doc of `BeamTemplateTriageAgent` in `contracts/stencils/stencils.go` got the same wording.
- F9, `internal/dobbyengine/stallchain_test.go`: renamed to `TestStallChain_AStallGoesFromItsNudgeAndPiecerToAKnockOff`.

Each fix is its own commit; the two self-check fixes are commits of their own.
`lym loom lint-comments` passes.
Gate: tier0 and its vet and guard steps pass for the changed packages.

## Self-check

- fix-code-consistency, LOW: `contracts/stencils/stencils.go` doc of `BeamTemplateTriageAgent` still said "under full autonomy"; fixed.
- fix-code-correctness, LOW: `stricterVerdict`'s unranked-verdict branch and comment became unreachable after F5; fixed.
- fix-proposal, LOW: the same `stricterVerdict` dead branch; merged with the finding above and fixed.

## Disputed

None.

## Deferred

None of my findings.
The guard tier1 run fails two tests in packages this round does not touch:
`internal/battencli` `TestNotifyRunParent_CarriesTheRunsAutonomy` (wants `autonomy: off`, gets `autonomy: halts`)
and `internal/tendercli` `TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub` (a shuttle send that did not land).
I did not verify them against an unchanged tree, since a second checkout is outside my write surface.
They need the parent's look.

## Rulings

None reached me.
