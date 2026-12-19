# Card 8 — classify-rebaseline-rules

**Create:**
- `internal/webstercore/classify.go`
- `internal/webstercore/classify_test.go`
- `plan:internal/webstercore#ViolationFacts` -> `type ViolationFacts struct`
- `plan:internal/webstercore#ViolationStep` -> `type ViolationStep int`
- `plan:internal/webstercore#StepClassifyViolation` -> `func StepClassifyViolation(f ViolationFacts) ViolationStep`
- `plan:internal/webstercore#BegunCardFacts` -> `type BegunCardFacts struct`
- `plan:internal/webstercore#BegunCardVerdict` -> `type BegunCardVerdict int`
- `plan:internal/webstercore#JudgeBegunCard` -> `func JudgeBegunCard(f BegunCardFacts) BegunCardVerdict`
- `plan:internal/webstercore#TestClassifyRebaselineRules` -> `func TestClassifyRebaselineRules(t *testing.T)`

**Edit:**
- `internal/websterengine#ClassifyViolation`
- `internal/websterengine#Rebaseline`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/websterengine#editableTerminalStatus`

**After:**
- `1-core-leaf`

**Intent:**
Move violation classification over whether a path is tracked or ignored, and the rebaseline's judgment of a begun card after a handle binding moved its recorded hash (D2), into `internal/webstercore/classify.go`, with no change of behaviour or words.

- `ViolationFacts` holds the finding's class, whether `readOnly` accepts its command, and, each nil until read in `ClassifyViolation`'s order,
  whether the written path lies under a run directory, under another worktree or its `_lym` (innermost worktree deciding), inside this worktree, and whether git ignores it.
  `StepClassifyViolation` returns policy, correctness, or the next read due.
  `ClassifyViolation` keeps its signature, its link resolution and its `OtherWorktrees` and `IgnoredPath` reads, and loops over the steps.
- `BegunCardFacts` holds, for one card of a begun batch whose card set is unchanged, whether the batch recorded hashes, whether this card is hashed,
  the recorded and current hashes, whether the batch is terminal, whether its status is editable, whether it records uncheckable findings, and whether the card is named with `--card`.
  `JudgeBegunCard` returns unchanged, done-changed, uncheckable-changed, unnamed or restamp, in `Rebaseline`'s order.
  `Rebaseline` keeps its reads and builds each refusal's text from the verdicts as today.
  A card whose recorded hash a record-batch binding moved to the bound card's content reads unchanged, so a rebaseline naming only another, edited card succeeds;
  that row holds the judgment alone.
  The 330 regression broke in the wiring, record-batch's binding not moving the recorded hash, which no hand-built row can reach,
  so `rebaseline_git_test.go`'s `TestRebaseline_AfterRecordBatchBoundBegunCard_Regression330` stays as it is, a standing fake on `newRealRecordFixture` beside `recordbatch_git_test.go` (D5), and the engine's cut card keeps it.

`internal/webstercore/classify_test.go` holds `TestClassifyRebaselineRules`, a tier0 table whose rows assert the step or verdict from literals:
each forced-correctness class, a read-only and a writing fabric reference, a parent write under a run directory, in another worktree, in a nested worktree,
outside every worktree, tracked and ignored inside this one;
and a begun card unchanged, unhashed, bound since begin (the 330 regression), edited in a done batch, edited in a batch with uncheckable findings, edited but unnamed, and edited and named.
They hold the rules of `auditseverity_test.go`'s `TestClassifyViolation` and `rebaseline_test.go`'s `TestBeginBatch_RewrittenBegunCardMovesRecordedHash_Regression330` and `TestRebaseline_ForeignEditToBegunCardStaysRefused`.
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** Two exported engine functions delegate their decisions to core functions with signatures, read order and words unchanged, so record-batch, run exit and the `rebaseline` verb are untouched.

**Commit:** 8: Move violation classification and the begun-card rebaseline rule into webstercore
