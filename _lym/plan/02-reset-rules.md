# Card 2 — reset-rules

**Create:**
- `internal/webstercore/reset.go`
- `internal/webstercore/reset_test.go`
- `plan:internal/webstercore#ResetRefusal` -> `type ResetRefusal struct`
- `plan:internal/webstercore#ResetRefusalKind` -> `type ResetRefusalKind string`
- `plan:internal/webstercore#ResetRefusal.Error` -> `func (r *ResetRefusal) Error() string`
- `plan:internal/webstercore#RefuseResetBatchPairing` -> `func RefuseResetBatchPairing(to string, batch int) *ResetRefusal`
- `plan:internal/webstercore#ResetBranchFacts` -> `type ResetBranchFacts struct`
- `plan:internal/webstercore#RefuseResetBranch` -> `func RefuseResetBranch(f ResetBranchFacts) *ResetRefusal`
- `plan:internal/webstercore#ResetBatch` -> `type ResetBatch struct`
- `plan:internal/webstercore#ResetRecordFacts` -> `type ResetRecordFacts struct`
- `plan:internal/webstercore#ResetRecordStep` -> `type ResetRecordStep struct`
- `plan:internal/webstercore#RefuseResetRecordedTarget` -> `func RefuseResetRecordedTarget(f ResetRecordFacts) ResetRecordStep`
- `plan:internal/webstercore#ResetTargetFacts` -> `type ResetTargetFacts struct`
- `plan:internal/webstercore#ResetTargetChoice` -> `type ResetTargetChoice struct`
- `plan:internal/webstercore#ChooseResetTarget` -> `func ChooseResetTarget(f ResetTargetFacts) ResetTargetChoice`
- `plan:internal/webstercore#ResetReach` -> `func ResetReach(to, sha, head string, reachable bool) ResetTargetChoice`
- `plan:internal/webstercore#ReportHeadFacts` -> `type ReportHeadFacts struct`
- `plan:internal/webstercore#RefuseReportHead` -> `func RefuseReportHead(f ReportHeadFacts) *ResetRefusal`
- `plan:internal/webstercore#ForeignDirt` -> `func ForeignDirt(to string, dirty, own []string, rerun string) *ResetRefusal`
- `plan:internal/webstercore#ResetVerb` -> `func ResetVerb(to string, batch int) string`
- `plan:internal/webstercore#OwnWrite` -> `type OwnWrite struct`
- `plan:internal/webstercore#OwnTrackedPaths` -> `func OwnTrackedPaths(writes []OwnWrite) []string`
- `plan:internal/webstercore#TestResetRules` -> `func TestResetRules(t *testing.T)`

**Edit:**
- `internal/websterengine#PlanReset`
- `internal/websterengine#refuseForeignBranch`
- `internal/websterengine#refuseBatchPairing`
- `internal/websterengine#refuseBatchStart`
- `internal/websterengine#refuseReportHeadBatch`
- `internal/websterengine#reportHeadSHA`
- `internal/websterengine#resolveResetSHA`
- `internal/websterengine#noStartToMoveTo`
- `internal/websterengine#resetRefusal`
- `internal/websterengine#resetVerb`
- `internal/websterengine#ownTrackedPaths`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/websterengine#recordedBatchesAfter`
- `internal/webstercore#WayForwardSteps`

**After:**
- `1-core-leaf`

**Intent:**
Move the reset's refusals and target choice (D2, the reset family) into `internal/webstercore/reset.go`, with no change of behaviour or words.
`PlanReset` keeps its reads, their order and its fixed refusal order; each decision between two reads becomes a core call.

- `ResetRefusal` carries the target, a `ResetRefusalKind`, the reason and the way forward, and `Error` renders
  `webster: reset --to <to> refused: <reason>; <way forward>`, the words `resetRefusal` builds today.
  `resetRefusal` keeps its signature and still returns `error`: it builds a `*webstercore.ResetRefusal` and returns it as that error, so its callers in `reset.go` do not change.
  Each engine wrapper that calls a core function returning `*ResetRefusal` checks the result for nil and returns a plain nil `error` then,
  never the typed nil, so a call that refuses nothing never reads as a refusal at `PlanReset`'s `err != nil` checks.
  `resetVerb` returns `webstercore.ResetVerb`.
  The kinds are one constant per refusal below, such as batch pairing, branch unknown, off the task branch, on the parent branch,
  no pre-fix head, no batch head, no batch start, later batch start, not begun, terminal, later begun, live recovery strand,
  unreadable report, not descending, missing commit, no latest head, not an ancestor and foreign dirt.
- `RefuseResetBatchPairing` is `refuseBatchPairing`'s rule: report-head and batch-start need a batch, the other three targets refuse one, an unknown target passes.
- `ResetBranchFacts` holds whether a branch reader is wired, the branch or its read error's text, and the parent branch when its read answered.
  `RefuseResetBranch` returns `refuseForeignBranch`'s three refusals, whose way forward names `git switch <task-branch>` and the re-run.
  `refuseForeignBranch` keeps both closure reads and their order, and hands their answers in.
- `ResetBatch` is the plain view of one batch record the reset reads: number, begun, terminal, status, start commit, kind and strand guid.
  `ResetRecordFacts` holds the target, the batch, whether a pre-fix head is recorded, whether any terminal batch recorded a head,
  the named batch's `ResetBatch`, the numbers of the later batches that `recordedBatchesAfter` returns for a start and for any record,
  whether a reed is wired (`ResetDeps.Reed` non-nil), and the strand's liveness once read, nil before.
  `RefuseResetRecordedTarget` returns the refusal of the target's recorded-target check, in today's order,
  or, for a report-head reset of a recovery batch with a strand guid whose liveness is unread while a reed is wired, a step that asks for that read.
  With no reed wired it asks for no read and refuses nothing on liveness, as `refuseReportHeadBatch` skips the check today.
  `refuseBatchStart` and `refuseReportHeadBatch` build the facts, read `gatefixer.StrandLive` only when the step asks, and call it again.
- `ResetTargetFacts` holds the target, the recorded starts, the missing commits, the pre-fix head and whether it exists, the batch's start,
  and the evidence bases' start and last head.
  `ChooseResetTarget` answers the archive-only reason of a start with no start to move to (`noStartToMoveTo`'s two reasons),
  the missing-commit refusal, whose clause `runplan.MissingCommitsClause` renders and the engine hands in,
  the commit for pre-fix, batch-start and last-batch-head, the last-batch-head refusal of no single latest head,
  the oldest start, or that the octopus merge base is due.
  `resolveResetSHA` keeps the report-head read and the octopus read, and maps a failed octopus read to `errStartUnresolvable` as today.
- `ResetReach` is the ancestor check after the head read: a target that is no ancestor of HEAD is archive-only for start and a refusal naming the reset to start otherwise.
- `ReportHeadFacts` holds the batch, whether its report read, the read error's text, the resolved head, whether it exists, the batch start and whether the head descends from it.
  `RefuseReportHead` returns `reportHeadSHA`'s refusals after the read; `ErrHeadSHAUnresolved` stays wrapped in the engine, since its words come from `resolveReportHead`.
- `ForeignDirt` returns the foreign-dirt refusal over the dirty paths less the run's own, or nil; `PlanReset` calls it only when the run is not standalone, as today.
- `OwnWrite` is one write event the run's sessions recorded, as `ownTrackedPaths` reads it: whether it succeeded, and its tracked worktree-relative path or that it has none.
  `OwnTrackedPaths` is the own-path rule the dirt check exempts: only succeeded writes count, a write with no tracked path counts not,
  each path once, sorted; a recovery session's write counts like any other, since the engine hands every session's events in.
  `ownTrackedPaths` keeps `loadRunWrites` and the `runplan.TrackedRel` read per write, builds the events and calls it.
  Reading each session's writes through its recorded engine stays `loadRunWrites`'s, held by `runwrites_test.go`'s `TestLoadRunWrites`, a kept standing fake on `shuttlefake`.

`internal/webstercore/reset_test.go` holds `TestResetRules`, a tier0 table whose rows build facts by hand and assert the returned kind, choice or commit, and the verb a way forward names, from literals.
It has a row for each refusal and choice above: every pairing row of `TestPlanReset_Resolution`, the foreign-branch steps of `reset_integration_test.go`'s `TestPlanReset`,
the batch-start and report-head rows, a start with no recorded start, a start with a missing start, an octopus start, a last-batch-head with no single latest head,
a non-ancestor start and a non-ancestor pre-fix, a report-head of a recovery batch with no reed wired, and foreign dirt with own paths exempted;
and own paths from a failed write (left out), a recovery session's succeeded write (kept), an untracked write (left out) and a path written twice (once).
The own-path rows guard a reset that would discard a change the run did not make, a critical break.
These rows hold the rules `TestPlanReset_Resolution` (`internal/websterengine/reset_test.go`) proves over `fakeGit`,
and the refusal and own-path steps of `TestPlanReset` and the refusal rows of `webstercli`'s `TestResetCmd`; the engine's reset flow keeps the reads they rest on.
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** Eleven unexported reset helpers in `reset.go` delegate their decisions to core functions, keeping their signatures, reads, order and words; only `PlanReset` and the CLI's `reset` reach them.

**Commit:** 2: Move the reset's refusals and target choice into webstercore
