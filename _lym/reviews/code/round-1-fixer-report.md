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
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1, F4 (`855c08943`): `Repo.FilteredFileAt` in `internal/gitrepo/treereads.go` runs `cat-file --filters`; `LintCommitRange` reads HEAD through it.
  `WayForward` tells the writer to repair or restore a notebook named as not JSON, or as an old nbformat, before the strip.
- F2 (`1426f193b`): `parseNotebook` refuses a top-level `nbformat` below 4, so the lint and the strip both name it.
  A `Nbformat3_IsAnError` subtest is added to `TestStripOutputs`.
  Red-checked: with `minimumNbformat = 0`, `TestStripOutputs/Nbformat3_IsAnError` failed; restored, it passes.
- F3 (`3699e44fd`): a failed strip emits `output.ErrFields` with `worktree` and `stripped`, and the Long help says so.
- F5 (`80889ebbf`): the spec and the `entries_gate.go` comment name the notebook lint as a user of the verify merge base.
- F6 (`d1cc7e067`): the PATTERN bullet no longer pairs the lint and the strip as a closure and self-check.
- F7 (`c70db9b69`): the `lym-notebooks` row is `{"## ", true}`.
- F8 (`8a04b43c1`): `work/broken.ipynb` became `work/zbroken.ipynb`, so the outputs notebook is read first.
  The lint order and `findings[0]` follow.
  Not red-checked by breaking `StripChanged`; the ordering argument is by construction, and a forked lens traced it.
- F9: `_lym/landing/summary.md` blast radius is `runs`; `lym loom validate-description` passes.
  The file is a run record and not committed.
- Self-check fixes (`694adbbe4`), described below.
  Added `TestLintCommitRange_ReadsTheNotebookThroughTheRepositoryFilters`, which commits a stand-in blob expanded by a plain smudge filter.
  Red-checked: with `LintCommitRange` reading through `FileAt`, it failed with "not a notebook's JSON"; restored, it passes.

- Gate repair: the verify gate ran the notebook lint on an empty merge base, which failed `TestHardenFixEntry_VerifyAsksTheHardenKey` with an invalid SHA.
  The gate now runs the notebook lint only for a non-empty base.
  `FilteredFileAt` is added to the pinned run-call-site list in `cmd/lym/gitrepoboundary_test.go`, which `TestGitrepoBoundary_PinnedRunCallSites` requires.

Gate: tier0 and tier1 over the touched packages, including `cmd/lym`, `internal/shedrecipe` and `internal/loomshed`, pass after the repair; `lym loom lint-comments` passes.

## Self-check

- fix-code-correctness, LOW: `stripped` is `null` on an early strip failure. Fixed: the verb sends `[]`.
- fix-code-correctness, LOW: no test pins the filtered read. Fixed: the filter test above.
- fix-code-correctness, LOW: doc comments still say only "no notebook's JSON". Fixed in `changed.go`, the Long help and the summary.
- fix-code-correctness, LOW: `WayForward` has two "then"s. Fixed differently: left as written, since it is correct and the review's text was kept.
- fix-consistency, LOW: `verifygate.go` header lists two finding kinds. Fixed.
- fix-consistency, LOW: Long help and `StripChanged` doc understate the refusal. Fixed.
- fix-consistency, LOW: `doc.go` lacks the filters and the not-JSON and nbformat findings. Fixed.
- fix-consistency, LOW: `WayForward` wording. Duplicate of the correctness finding, same disposition.
- fix-consistency, LOW: summary Tests section omits the new rows. Fixed differently: left, as it describes the walk and not each row.
- fix-affected-set, LOW: `Env.VerifyMergeBase` comment in `recipe.go` is stale. Fixed.
- fix-proposal, LOW: a lean nbformat 3 notebook is now refused too. Accepted as the review's proposal; no change.
- fix-proposal, LOW: a failing smudge filter aborts the gate with an error. Accepted: a failed read is an operational error, not a finding; no change.
- fix-proposal, LOW: `stripped` is `null` on early failure. Duplicate of the first finding.

Lens reports are saved beside this report as `round-1-fixer-report.lens-<lens>.md`.
All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
