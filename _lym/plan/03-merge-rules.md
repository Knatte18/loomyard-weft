# Card 3 — merge-rules

**Create:**
- `internal/webstercore/merge.go`
- `internal/webstercore/merge_test.go`
- `plan:internal/webstercore#HeadWording` -> `type HeadWording struct`
- `plan:internal/webstercore#ParentMergeFacts` -> `type ParentMergeFacts struct`
- `plan:internal/webstercore#ParentMergeVerdict` -> `type ParentMergeVerdict struct`
- `plan:internal/webstercore#JudgeParentMerge` -> `func JudgeParentMerge(f ParentMergeFacts) ParentMergeVerdict`
- `plan:internal/webstercore#ParentTipsFacts` -> `type ParentTipsFacts struct`
- `plan:internal/webstercore#ParentTipsRefusal` -> `func ParentTipsRefusal(f ParentTipsFacts) string`
- `plan:internal/webstercore#WalkStep` -> `type WalkStep int`
- `plan:internal/webstercore#StepParentWalk` -> `func StepParentWalk(parents int, rejection string) WalkStep`
- `plan:internal/webstercore#HeadMismatchText` -> `func HeadMismatchText(subject, reportHead, tip string, w HeadWording) string`
- `plan:internal/webstercore#ParentMergeRefusalText` -> `func ParentMergeRefusalText(subject, reportHead, head, merge, reason string, w HeadWording) string`
- `plan:internal/webstercore#ReconcileWarning` -> `func ReconcileWarning(subject, reportHead, head string, merges []string) string`
- `plan:internal/webstercore#MidMergeRefusal` -> `func MidMergeRefusal(worktree string, inProgress bool) string`
- `plan:internal/webstercore#FixCommitVerdict` -> `func FixCommitVerdict(parents int, tipsErr, rejection string) (rejected bool, reason string)`
- `plan:internal/webstercore#TestMergeRules` -> `func TestMergeRules(t *testing.T)`

**Edit:**
- `internal/websterengine#parentMergeRejection`
- `internal/websterengine#resolveParentTips`
- `internal/websterengine#walkParentMerges`
- `internal/websterengine#parentMergeRefusal`
- `internal/websterengine#reconcileHead`
- `internal/websterengine#refuseMidMerge`
- `internal/websterengine#fixCommitRejection`
- `internal/websterengine#headRefusal`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/websterengine#mergeReader`
- `internal/websterengine#reportHeadRefusal`
- `internal/webstercore#WayForwardSteps`

**After:**
- `1-core-leaf`

**Intent:**
Move the merge rules (D2: parent-merge rejection, report-head reconcile, fix-commit rejection, mid-merge refusal) into `internal/webstercore/merge.go`, with no change of behaviour or words.
Every git read stays in `gitwrap.go`, at its place and in its order; the decisions between reads become core calls.

- `ParentMergeFacts` holds a merge commit's parent count and, each nil until read, whether its second parent is on a parent tip (or the read error's text),
  whether its parents merge cleanly (or the error), and whether its tree equals the clean merge (or the error).
  `JudgeParentMerge` returns either the next read due, in `parentMergeRejection`'s order, or the verdict: accepted, or the rejection reason in today's words, every read error rejecting so the check fails closed.
  `parentMergeRejection` keeps its signature and loops: read what the verdict asks, set the fact, judge again.
- `ParentTipsFacts` holds whether a parent-branch function is wired, the branch or its error's text, and how many of the local and origin refs resolved.
  `ParentTipsRefusal` returns `resolveParentTips`'s three refusal texts, or `""`.
- `StepParentWalk` is the walk's step over one commit: fewer than two parents ends in the head mismatch, a rejection ends in the parent-merge refusal, otherwise the walk goes on.
  `HeadMismatchText` and `ParentMergeRefusalText` render those two refusals' words over a `HeadWording`, the core's exported struct of the reset step, the re-run and when to redo a merge.
  `headRefusal` stays the engine's own struct with its unexported fields, so the literals of `reportHeadRefusal`, `acceptAuditHeadRefusal` and `recordGatePass`'s zero value do not change;
  a method on it returns the `webstercore.HeadWording` of its three fields, and `walkParentMerges` and `parentMergeRefusal` pass that to the core.
  `walkParentMerges` keeps `headMismatchError`, which wraps the rendered text, so `errors.As` callers are unchanged.
- `ReconcileWarning` renders `reconcileHead`'s fast-forward warning over the walked merges; an equal head returns no warning, as today.
- `MidMergeRefusal` returns `refuseMidMerge`'s refusal text, or `""` when no merge is in progress; `refuseMidMerge` keeps its probe and wraps a probe failure as today.
- `FixCommitVerdict` is `fixCommitRejection`'s per-commit rule: a non-merge commit qualifies, a merge is rejected with the tips error once that resolution failed, or with its rejection reason.

`internal/webstercore/merge_test.go` holds `TestMergeRules`, a tier0 table whose rows build the facts by hand and assert the next read, the verdict kind, the walk step and the verb a way forward names, from literals.
Its rows are the cases of `gitwrap_test.go`'s `TestReconcileReportHead_Refusals` and `TestReconcileReportHead_UncleanParentMergesRefused` as facts:
a merge of a non-parent branch, a hand-made two-parent commit, a conflicting resolution, an evil merge, an octopus, no parent branch, a branch on origin alone,
a non-merge commit after the report head, a report head that is itself a merge, an equal head and accepted merges on top;
plus a mid-merge in progress and none, and the fix-commit verdicts of `verifygate_integration_test.go`'s merge tests.
They hold the rules those `gitwrap_test.go` tests, `TestRefuseMidMerge`, `TestRefuseMidMerge_LinkedWorktree` and the `fakeGit` rows of
`TestRecordBatch_HeadSHAMismatchErrors`, `TestRecordBatch_ParentMovedHead` and `TestRecordBatch_MergeInProgressRefusedThenSucceeds` prove.
`gitwrap_test.go`'s probe tests of the wrapper itself stay (D4).
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** Eight unexported helpers of `gitwrap.go` delegate their decisions to core functions; signatures, read order, error types and words are unchanged, and `headRefusal` keeps its fields and gains one converting method, so its literals in `gitwrap.go`, `auditledger.go` and `verifygate.go` compile unchanged.

**Commit:** 3: Move the merge rules into webstercore
