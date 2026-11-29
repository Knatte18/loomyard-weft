# Card 8 — task-patch-discard-rules

**Create:**
- `plan:internal/fabriccore#SkippedPath` -> `func SkippedPath(path string, skip []string) bool`
- `plan:internal/fabriccore#FirstParentCommit` -> `type FirstParentCommit struct`
- `plan:internal/fabriccore#MergeInOnlyFacts` -> `type MergeInOnlyFacts struct`
- `plan:internal/fabriccore#JudgeMergeInOnly` -> `func JudgeMergeInOnly(facts MergeInOnlyFacts) (decided, mergeInOnly bool, ask string)`
- `plan:internal/fabriccore#FieldDiscardBranch` -> `const FieldDiscardBranch Field = "discard_branch"`
- `plan:internal/fabriccore#FieldDiscardOriginBranch` -> `const FieldDiscardOriginBranch Field = "discard_origin_branch"`
- `plan:internal/fabriccore#FieldDiscardOrigin` -> `const FieldDiscardOrigin Field = "discard_origin"`
- `plan:internal/fabriccore#FieldDiscardAncestry` -> `const FieldDiscardAncestry Field = "discard_ancestry"`
- `plan:internal/fabriccore#DiscardFacts` -> `type DiscardFacts struct`
- `plan:internal/fabriccore#DiscardRule` -> `func DiscardRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#DiscardOriginRule` -> `func DiscardOriginRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#DiscardJob` -> `func DiscardJob(snapshot Snapshot) TeardownJob`
- `plan:internal/fabriccore#DiscardOutcome` -> `type DiscardOutcome struct`
- `plan:internal/fabriccore#DiscardVerdict` -> `func DiscardVerdict(snapshot Snapshot) DiscardOutcome`
- `plan:internal/fabriccore_test#TestSkippedPath` -> `func TestSkippedPath(t *testing.T)`
- `plan:internal/fabriccore_test#TestJudgeMergeInOnly` -> `func TestJudgeMergeInOnly(t *testing.T)`
- `plan:internal/fabriccore_test#TestDiscardFlows` -> `func TestDiscardFlows(t *testing.T)`
- `plan:internal/fabricengine#DiscardSnapshotForTest` -> `func DiscardSnapshotForTest(t *Topology, l *lymcwd.Location, slug, rerun string) (local, origin fabriccore.Snapshot, res fabriclayout.DiscardResult, err error)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#Fabric.ReadTaskPatch`
- `internal/fabricengine#Fabric.MergeInOnly`
- `internal/fabricengine#Topology.DiscardTaskBranch`
- `internal/fabricengine#discardTaskBranchOnOrigin`
- `internal/fabricengine_test#TestFabric_ReadTaskPatch`
- `internal/fabricengine_test#TestFabric_MergeInOnly`
- `internal/fabricengine_test#TestDiscardTaskBranch`

**Delete:**
- `internal/fabricengine#skippedPath`
- `internal/fabricengine#archiveDiscardedTips`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#runRule`
- `internal/fabricengine#Topology.holdTeardown`
- `internal/fabricengine#deleteArchivedTaskBranch`
- `internal/fabricengine#createArchiveTag`
- `internal/fabricengine#pushArchiveTag`
- `internal/fabriccore#ActionTag`
- `internal/fabriccore#ActionTagPush`
- `internal/fabriccore#ActionRefDelete`
- `internal/fabriccore#SeamDiscardOrigin`
- `internal/fabriccore#TeardownJob`

**Intent:** Move the rules of the task patch's skip list and the merge-in-only history test into `internal/fabriccore`'s new `taskpatch.go`, and run `DiscardTaskBranch` as core rules through `runRule` in its new `taskbranchdiscard.go`.
The discard follows the parent's added entry "TakeOverRun, HandOverTips and DiscardTaskBranch carry D3 as core rules", as card 10 does for the merge verbs.
The engine keeps the diffs, the log, the teardown lock and its hand-off, every read and the runners (D2, D3, D4).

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

**The discard's local half.** `Snapshot` gains `Discard DiscardFacts`.
`DiscardFacts` holds the slug, the rerun command, the pair's worktree, the task branch, the local tip, origin's branch name once read, origin's tip once read, whether the store has an origin remote, and the two containment answers once read.
The engine takes the slug's teardown lock through `holdTeardown` before `runRule`, with today's wait and refusal, and keeps it until the remote half ends, as today.
`DiscardRule` answers:
- `PhaseUnderLock` reads `FieldDiscardBranch`: the pair's task branch and its local tip.
- With no local tip, `FieldDiscardOriginBranch` reads the first of the pair's names origin holds, which replaces the branch when origin holds one.
- With a local tip, an `ActionTag` of the local tip under its archive tag, then an `ActionRefDelete` of the local branch under that tag.
  The tag's runner runs `createArchiveTag`, and the delete's runner runs `deleteArchivedTaskBranch`'s local half through `destroy.go`, recording `KindBranchDeleted` as today.
  A failed tag ends the list before the delete, and the verdict wraps it in `ErrArchiveFailed`.
- `DiscardJob` builds the teardown job from the snapshot: the discard kind, the slug, the worktree, the branch, the local tip as the task tip, and the rerun command.
  The engine hands it to `holdTeardown`'s finish, as today.

**The discard's remote half.** `SeamDiscardOrigin`'s runner, which the teardown child runs, runs `DiscardOriginRule` through its own `runRule` in place of `discardTaskBranchOnOrigin`'s body, under the child's lock and with the job's facts.
- `PhaseOrigin` reads `FieldDiscardOrigin`: whether the store has an origin remote, origin's tip when it has one, and the fetch of the branch when origin holds it, with today's error texts.
- With neither tip, the rule ends with nothing done.
- With both tips, `FieldDiscardAncestry` asks whether the local tip is in origin's, and only when it is not, whether origin's tip is in the local one, with today's error text for a failed comparison.
- The tags follow:
  - an absent origin tip tags the local one;
  - an absent local tip tags origin's;
  - a local tip in origin's tags origin's tip once for both;
  - an origin tip in the local one tags the local tip once for both;
  - otherwise it tags the local tip, then origin's.
  Each tag is an `ActionTag` followed by an `ActionTagPush`, whose runners run `createArchiveTag` and `pushArchiveTag` with the child's sleep, so the push keeps its inner retry (D3), and a failure wraps `ErrArchiveFailed` as `archiveTaskTip` does.
- Last, when origin holds the branch, an `ActionRefDelete` of the branch on origin, leased on the origin tip the read took, whose runner runs `deleteArchivedTaskBranch`'s origin half.
  Every tag push comes before that delete, and a failed one ends the list with no delete.
- `DiscardVerdict` gives the archive tags, each once and in that order, and whether origin's branch was deleted.

Every runner records exactly today's `Mutations` entries (D4).
No path starts more git processes than today's code.

Tests, `internal/fabriccore`'s new `taskpatch_test.go` and `taskbranchdiscard_test.go`, tier0, about 0.1 seconds added to one tier0 run:
- `TestSkippedPath`: an exact entry, a directory entry, a near miss and an empty list.
- `TestJudgeMergeInOnly` takes the rows of `TestFabric_MergeInOnly` as made-up commits: since at HEAD, a merge of the parent, a fast-forward, a task commit, a merge of a second parent outside the parent, and since off the first-parent line.
- `TestDiscardFlows` walks both rules. Its rows pin:
  - the branch read under the lock, and origin's branch name asked only with no local tip;
  - no local tip listing no tag and no delete;
  - the local tag before the local delete, and a failed tag ending the list with no delete and the archive-failed verdict;
  - the job's facts;
  - the remote half doing nothing with neither tip;
  - each tag choice: each absent side, each containment, and divergence tagging both in order;
  - the containment asks in today's order;
  - every tag push before the delete on origin, a failed push ending the list with no delete, and the lease on origin's tip;
  - no delete on origin when origin holds no branch;
  - the verdict's tags and deleted answer.

Kept and deleted tests:
- `TestFabric_ReadTaskPatch` deletes `SkippedUntrackedFileIsLeftOut` and `UntrackedFileUnderSkippedDirectoryIsLeftOut`, held by `TestSkippedPath`.
  It keeps `TrackedFileOfSkippedNameCounts`, which alone shows a tracked file never enters the untracked list the skip applies to.
- `TestFabric_MergeInOnly` keeps `AfterMergeOfTheParent` and `AfterTaskCommit`, the log and ancestry reads over git.
  Its other rows are deleted, held by `TestJudgeMergeInOnly`.
- `TestDiscardTaskBranch` deletes `LocalTipContainedInOriginArchivesOriginTip` and `OriginTipContainedInLocalArchivesLocalTip`, held by `TestDiscardFlows`' containment rows.
  It keeps `DivergedTipsAreBothArchived`, which becomes the discard flow's seam test (D6).
  It runs through `DiscardSnapshotForTest`, which returns both halves' snapshots with the remote half run in process, as a test binary runs it.
  It asserts the phases read and their facts, both tags on origin, and the exact `Mutations` entries of the discard's result, which shows the verb's printed `mutations` array unchanged (D4, D5).

`internal/fabriccore/doc.go` gains the discard flow's paragraph.

**ImpactSummary:** `ReadTaskPatch`, `MergeInOnly` and `DiscardTaskBranch` keep their signatures, errors and results, so `loomcli` and `battencli` are unaffected. The teardown child's discard seam call keeps its name and now runs the core's remote-half rule.
