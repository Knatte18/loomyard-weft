# Card 1 — review-and-describe-phases

**Edit:**
- `internal/reportengine#jacquardPhaseTable`
- `internal/reportengine#loomPhases`
- `internal/reportengine#PhaseWebster`
- `internal/reportengine#PhaseWrite`
- `internal/reportengine#loomRowPhases`
- `internal/reportengine#TestComputeTiming`

**Extends:**
- `internal/reportengine/doc.go`

**Intent:**
Take code review and the change description out of the implementer phase of a tapestry or jacquard run, so `webster` times the implementer row alone.

- In `jacquardPhaseTable`, the `loomshed.NameCodeBouncer` family (Code-Bouncer, Code-Burler-Review, Code-Burler-Fix) maps to `PhaseReview` instead of `PhaseWebster`.
  The `loomshed.NameWeave` and `legacyImplementerRow` families stay under `PhaseWebster`.
- In `loomPhases`, `loomshed.NameDriftVerify` and `loomshed.NameDriftRecheck` map to `PhaseReview`, and `loomshed.NameDescribe` maps to `PhaseWrite`.
  This is the mapping darn and hardener runs already use for the same rows, so a phase name means one thing across recipes.
- `tapestryPhaseTable` copies the jacquard table and needs no change.
- `recipePhases` derives a recipe's phases from its table, so tapestry and jacquard now hold `write` and `review`, and `phaseMedians` reports them for both recipes with no further change.
- Comment `PhaseWebster` as the implementer row, Weave, alone.
  Reword `PhaseWrite`'s comment so it covers every recipe's Describe row beside a darn run's writer, and `PhaseReview` as the review of the committed diff in every recipe.
- `doc.go`'s `# Timing` section gains one sentence after the jacquard-table sentence:
  in a tapestry or jacquard run the code review rows and Drift-Verify and Drift-Recheck count under review and Describe under write, so the webster phase is the implementer row alone.

`RowPhase` is the one consumer outside the package, through `internal/beamcli/dobbydeps.go` into `internal/dobbyengine`'s row-overrun bound.
That bound now takes a moved row's recipe median of `review` or `write`, and a phase with fewer landed runs than its minimum falls back to the fixed bound; no code there changes.

Tests:
- `loomRowPhases`: the Drift-Verify, Drift-Recheck and Code-family entries change to `PhaseReview`, and Describe's to `PhaseWrite`.
- `TestComputeTiming`: every row whose expected phases count one of the moved rows takes the new split, its seconds recomputed from the row stamps, never from the code under test.
  The rows asserting `PhaseWebster` seconds are the first landed run, "a history holding one row of every table entry", "a run counts its Code rows under webster and PR-Review under publish-finalize" and "a skipped Describe ...".
  The Code-rows row is renamed to say the Code rows count under review, and the skipped-Describe row to name Describe's write phase.
  Rows whose histories hold no moved row keep their figures.
- This card adds no test and widens none: 0 s on one `tier0` run.

**ImpactSummary:** The timing report's tapestry and jacquard `webster` phase shrinks to the implementer row, with the review rows under `review` and Describe under `write`; dobby's row-overrun bound reads those medians through `RowPhase`.

**Commit:** 1: report timing counts code review and Describe apart from the implementer row
