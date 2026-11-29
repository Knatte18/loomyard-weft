# Card 8 — task-patch-discard-rules

**Create:**
- `plan:internal/fabriccore#SkippedPath` -> `func SkippedPath(path string, skip []string) bool`
- `plan:internal/fabriccore#FirstParentCommit` -> `type FirstParentCommit struct`
- `plan:internal/fabriccore#MergeInOnlyFacts` -> `type MergeInOnlyFacts struct`
- `plan:internal/fabriccore#JudgeMergeInOnly` -> `func JudgeMergeInOnly(facts MergeInOnlyFacts) (decided, mergeInOnly bool, ask string)`
- `plan:internal/fabriccore#DiscardTipFacts` -> `type DiscardTipFacts struct`
- `plan:internal/fabriccore#DiscardTipStep` -> `type DiscardTipStep struct`
- `plan:internal/fabriccore#JudgeDiscardTips` -> `func JudgeDiscardTips(facts DiscardTipFacts) DiscardTipStep`
- `plan:internal/fabriccore_test#TestSkippedPath` -> `func TestSkippedPath(t *testing.T)`
- `plan:internal/fabriccore_test#TestJudgeMergeInOnly` -> `func TestJudgeMergeInOnly(t *testing.T)`
- `plan:internal/fabriccore_test#TestJudgeDiscardTips` -> `func TestJudgeDiscardTips(t *testing.T)`

**Edit:**
- `internal/fabricengine#Fabric.ReadTaskPatch`
- `internal/fabricengine#Fabric.MergeInOnly`
- `internal/fabricengine#archiveDiscardedTips`
- `internal/fabricengine_test#TestFabric_ReadTaskPatch`
- `internal/fabricengine_test#TestFabric_MergeInOnly`
- `internal/fabricengine_test#TestDiscardTaskBranch`

**Delete:**
- `internal/fabricengine#skippedPath`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#discardTaskBranchOnOrigin`
- `internal/fabricengine#Topology.DiscardTaskBranch`
- `internal/fabricengine#deleteArchivedTaskBranch`

**Intent:** Move the rules of the task patch's skip list, the merge-in-only history test and the discard's choice of tips to archive into `internal/fabriccore`'s new `taskpatch.go`. The engine keeps the diffs, the log and the tag pushes (D3).

**The skip list.** `SkippedPath` is today's `skippedPath`.
`ReadTaskPatch` asks it for each untracked path.

**The merge-in-only history.** `FirstParentCommit` holds a commit's SHA and parents.
`MergeInOnlyFacts` holds the first-parent commits from HEAD, the `since` commit, and one parent-ancestry answer per commit read so far.
`JudgeMergeInOnly` walks the commits in order:
- reaching `since` decides true;
- a read answer of false decides false;
- the first commit with no answer yet asks for the ancestry of its tip: the second parent of a merge commit, and otherwise the commit itself;
- running out of commits decides false.
`Fabric.MergeInOnly` reads the log once and one ancestry per ask, as today, so it starts no more git processes.

**The discard's tips.** `DiscardTipFacts` holds the local and origin tips and the two containment answers once read.
`JudgeDiscardTips` names the tags to make:
- an absent origin tip tags the local one;
- an absent local tip tags the origin one;
- otherwise it asks whether the local tip is in origin's, and tags origin's tip once for both when it is;
- otherwise it asks whether origin's tip is in the local one, and tags the local tip once for both when it is;
- otherwise it tags both.
`archiveDiscardedTips` runs `archiveTaskTip` for each tag in today's order and keeps its errors and the containment errors' texts.
`discardTaskBranchOnOrigin`, which the teardown child runs, calls it unchanged.

Tests, `internal/fabriccore`'s new `taskpatch_test.go`, tier0, about 0.05 seconds added to one tier0 run:
- `TestSkippedPath`: an exact entry, a directory entry, a near miss and an empty list.
- `TestJudgeMergeInOnly` takes the rows of `TestFabric_MergeInOnly` as made-up commits: since at HEAD, a merge of the parent, a fast-forward, a task commit, a merge of a second parent outside the parent, and since off the first-parent line.
- `TestJudgeDiscardTips`: each absent side, each containment, divergence, and the asks.

Kept and deleted tests:
- `TestFabric_ReadTaskPatch` deletes `SkippedUntrackedFileIsLeftOut` and `UntrackedFileUnderSkippedDirectoryIsLeftOut`, held by `TestSkippedPath`.
  It keeps `TrackedFileOfSkippedNameCounts`, which alone shows a tracked file never enters the untracked list the skip applies to.
- `TestFabric_MergeInOnly` keeps `AfterMergeOfTheParent` and `AfterTaskCommit`, the log and ancestry reads over git.
  Its other rows are deleted, held by `TestJudgeMergeInOnly`.
- `TestDiscardTaskBranch` deletes `LocalTipContainedInOriginArchivesOriginTip` and `OriginTipContainedInLocalArchivesLocalTip`, held by `TestJudgeDiscardTips`.
  It keeps `DivergedTipsAreBothArchived`, the containment reads and both tags on origin.
  That row also asserts the exact `Mutations` entries of the discard's result, which shows the verb's printed `mutations` array unchanged (D4, D5).

**ImpactSummary:** Three engine members ask the core and one moves there; `ReadTaskPatch`, `MergeInOnly` and `DiscardTaskBranch` keep their signatures and results, so `loomcli` and `battencli` are unaffected.
