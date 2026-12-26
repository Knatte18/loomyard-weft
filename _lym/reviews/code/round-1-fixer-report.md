---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The restore of origin.RecurType runs for every merged chore with an empty RecurType, without the proposed `incoming.Recur == \"\"` condition. When origin changed both the period and the labels and the commit cleared recur, the merge keeps origin's recur and the commit's empty recur_type, and settleChore would replace the former type bug with enhancement."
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

# Fixer report, round 1

All nine findings are fixed and committed, one commit per finding (F2 and F3 share one, since both change `recurschedule.go`).
The self-check added four commits.

## Changes

- F1 (fixed differently): `replayRun.changeEntry` gives a merged chore with no former type origin's `recur_type`.
  Two rows in `TestFabricReplay` cover a clear against changed labels and against a changed period.
- F2: a period's start is a calendar date as midnight UTC, and `recurTime.in` takes the location.
  The row `Daily_ADayWhoseMidnightTheClockSkips` covers America/Santiago.
  A step of `TestFileRecurringFilesOneReleasedTaskPerPeriod` may now name its zone after a space.
- F3: `recurrenceOf` writes `next unknown` for a zero next filing.
  I also updated the `recur_next` sentence in the docstring of `outputGetTask`.
- F4: `importNote` and `foldIssue` drop the chore label.
  `TestImportIssueNewEntry` and `TestImportIssueFold` now pass a `chore` label.
- F5: `raddleBoardContext` leaves the chore type out of `TypeLabels`, asserted in `readsRaddleContextStep`.
- F6: the type select offers chore only on a chore's form.
- F7: the `FileRecurring` seam comment in `dobbyengine` is reworded.
- F8: the `lym board get` help names `recur_text` and `recur_next`.
  I dropped one redundant example so that `cli.go` keeps its line count.
- F9: the three docstrings state their rule without naming another function.

## Red checks

With the covered code broken, each of these ran and failed, and the code was restored to a clean tree afterwards:

- F1: both new `TestFabricReplay` rows; the first was refused, and the second held the wrong `recur_type`.
- F2: `Daily_ADayWhoseMidnightTheClockSkips` filed nothing on 6 September.
- F4: `TestImportIssueNewEntry/issue_labels_filtered_to_the_vocabulary` and `TestImportIssueFold` were refused.
- F5: `TestReadsFamily_OverAPairHub/RaddleBoardContext` (tier1) saw `chore` in `TypeLabels`.

`lym gate test --guards` passed over the changed packages, and the tier1 `TestReadsFamily_OverAPairHub` passed before its red check.

## Self-check

- fix-code-correctness, LOW, the import refusal lists `chore` (F4): fixed; the refusal lists the other types.
- fix-code-correctness, LOW, a new entry's form can open on `chore` (F6): fixed.
- fix-proposal, LOW, the import refusal lists `chore`: same as the first line, fixed.
- fix-proposal, LOW, a new entry's form can open on `chore`: same as the second line, fixed.
- fix-code-consistency, LOW, `BoardContext.TypeLabels` doc stale: fixed.
- fix-code-consistency, LOW, `fileRecurringTask` docstring and reason still name the period at now: fixed.
- fix-code-consistency, LOW, `internal/boardengine/doc.go:501` names the period read in UTC: disputed, premise false.
  Lines 503-504 of the same paragraph say that a chore with `recur_at` files at that time instead, with its time and period read in the caller's location.

## Disputed

None among the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
