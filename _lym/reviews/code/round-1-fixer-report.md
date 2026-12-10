---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`d4a4379d5`): `internal/runpusher/parent.go` gains `holdWholeParentPush` and `landingAccounted`, with behaviour unchanged.
  `TestHoldWholeParentPush` replaces `TestParentOwnedRefusalNamesTheAdoptOfItsSubject`, whose two assertions are rows of it.
  `TestLandingAccounted` holds the recorded, dropped and neither rows.
  Red-checked: with the owner branch disabled, the three owned-elsewhere rows failed;
  with the dropped term removed, `ADroppedRunIsAccountedFor` failed.
- **F1, from the self-check** (`f02aa844b`): a `TestRun` row drives a pass with the parent owned elsewhere over fake seams.
  Red-checked: with `pushParent` ignoring `stop`, it failed with tip `abc` pushed and the branch pushed.
- **F2** (`b51a7274c`): `planparser.IsTopLevelPlanFile` is exported and `journalNameOK` calls it.
  `loomcore.PlanSubjectFiles` takes it as a predicate, and `loomcli` compares against `runplan.PlanOverviewFile`.
  `TestRestoreRenumber` gains a row for a card name with a space, which left `TestPlanSubjectFiles`.
  Red-checked: `TestPlanSubjectFiles` failed with the predicate ignored,
  and the new row failed with the card pattern widened to admit spaces.
- **F3** (`93c3acfe2`): `TestRiskBudgetRefusals` replaces the two refusal tests.
  Red-checked: the unknown-profile row and the below-budget row each failed with its function returning nil.
- **F4** (`a4e61013a`): the study preamble and the README entry are reworded.
- **Change description**: `_lym/landing/summary.md` now matches F1, F2 and F4. `lym loom validate-description` passes.

`lym gate test` passed on `internal/runpusher`, `internal/loomcore`, `internal/planparser` and `internal/loomcli` after F1 to F4,
and on `internal/runpusher` again after the `TestRun` row.

Not changed, outside this change set: the card file pattern in `internal/planparser/join.go` admits names with spaces,
which the one in `restore.go` rejects.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, description names the removed test: fixed.
- fix-code-consistency, LOW, description calls the dropped-run rule untested and omits the new functions: fixed.
- fix-code-consistency, LOW, description repeats the hub-only overstatement: fixed.
- fix-code-consistency, LOW, description says `subjectpath.go` decides which plan files are hashed: fixed.
- fix-proposal, LOW, no test shows that `pushParent` acts on the owner hold: fixed.

## Disputed

## Deferred

## Rulings
