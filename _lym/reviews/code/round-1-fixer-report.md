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
  - id: F5
    disposition: fixed-differently
    reason: "The closing list of land_notice, orch_wake_batched and both Go comments name the dossier line as proposed. The dossier line is not added to the exception to batched landing lines: that clause is about landings that changed a file of the parent branch, and Dossier-File halts on any changed path (internal/loomshed/dossierfile.go), so a dossier run is never in that set."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: `checkDossierLabel` takes the prior entry and refuses a write that turns a dossier into a task or a project.
  `validateLabels` passes `prior`.
  New row `dossier promoted with its dossier label swapped for another type` in `TestValidateLabels`;
  red-checked before the fix, where it failed with `got nil`.
- F2: `readStoredRecordStartRefusal` refuses a dossier.
  New row `ADossierIsRefused` in `TestReadStoredRecordStartRefusal`;
  red-checked before the fix, where it failed with a nil refusal.
- F3: `wireDarn` drops the bug passage and gives the red-first gate no labels when `darn.dossier` is on.
  `docs/overview.md` and `darn-recipe.yaml` state the exception.
  No test added.
- F4: the three stop steps no longer say `your one output file`.
- F5: the setting comments name the dossier line.
- F6: the package doc says a wait on a dossier ends when it leaves the board.
- F7: the board-refusal halt covers an invalid write as well as an absent or done entry.
- F8: the two docstrings, the test file's header and the subtest name include groundwork.

F1, F2 and F3 were each gated before their commit.
F2's commit changed one comment's wording after its gate, checked with `go vet` and the comment lint.
F4 to F8 were gated together and committed one by one, since their files do not overlap.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, F3 text in `docs/overview.md` and `darn-recipe.yaml`: fixed.
- fix-code-consistency, LOW, F8 twin in `roleguard_test.go`: fixed.
- fix-proposal, LOW, F1 refuses one write only: fixed with own change.
  The docstrings now claim the refusal for one write.
  A write that only relabels a dossier note is still accepted, and a second write can then make it a task.
  I added no refusal of that relabel, which no finding asked for and which would stop retyping a note filed as a dossier.
- fix-proposal, LOW, F5 exception clause: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
