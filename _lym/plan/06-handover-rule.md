# Card 6 — handover-rule

**Create:**
- `plan:internal/fabriccore#FieldOwedTip` -> `const FieldOwedTip Field = "owed_tip"`
- `plan:internal/fabriccore#FieldOwedTipAncestry` -> `const FieldOwedTipAncestry Field = "owed_tip_ancestry"`
- `plan:internal/fabriccore#FieldOwedTipNamed` -> `const FieldOwedTipNamed Field = "owed_tip_named"`
- `plan:internal/fabriccore#FieldParentAhead` -> `const FieldParentAhead Field = "parent_ahead"`
- `plan:internal/fabriccore#ActionOwnerTag` -> `const ActionOwnerTag ActionKind = "owner_tag"`
- `plan:internal/fabriccore#ActionParentReset` -> `const ActionParentReset ActionKind = "parent_reset"`
- `plan:internal/fabriccore#ActionNoticePost` -> `const ActionNoticePost ActionKind = "notice_post"`
- `plan:internal/fabriccore#ActionHandOverMarkWrite` -> `const ActionHandOverMarkWrite ActionKind = "hand_over_mark_write"`
- `plan:internal/fabriccore#HandOverFacts` -> `type HandOverFacts struct`
- `plan:internal/fabriccore#HandOverRule` -> `func HandOverRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#HandOverOutcome` -> `type HandOverOutcome struct`
- `plan:internal/fabriccore#HandOverVerdict` -> `func HandOverVerdict(snapshot Snapshot) HandOverOutcome`
- `plan:internal/fabriccore_test#TestHandOverFlows` -> `func TestHandOverFlows(t *testing.T)`
- `plan:internal/fabricengine#HandOverSnapshotForTest` -> `func HandOverSnapshotForTest(prime *lymcwd.Location, req HandOverRequest) (fabriccore.Snapshot, HandOverResult, error)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore#Action`
- `plan:internal/fabriccore#ActionOwnerArchive`
- `internal/fabricengine#HandOverTips`
- `internal/fabricengine_test#TestHandOverTips`

**Delete:**
- `internal/fabricengine#handOverNotice`
- `internal/fabricengine#pushOwedCodeTip`
- `internal/fabricengine#parentAheadByOwnMergeOnly`
- `internal/fabricengine#archiveParentMerge`
- `internal/fabricengine#deleteGivenUpCodeBranch`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#runRule`
- `internal/fabricengine#lastTransitionCodeTip`
- `internal/fabricengine#holdsCommit`
- `internal/fabricengine#archiveOwnerTip`
- `internal/fabricengine#updateRemoteBranch`
- `internal/fabricengine#deleteRemoteBranch`
- `internal/fabricengine#createTagAt`
- `internal/fabricengine#pushArchiveTag`
- `internal/fabricengine#resetKeepUnderArchive`
- `internal/fabricengine#WriteHandOverMark`
- `internal/fabricengine#SetOwedTipPushedHookForTest`
- `internal/fabricengine#SetArchiveTagPushHookForTest`

**Intent:** Run `HandOverTips` as a core rule through `runRule`, as card 10 does for the merge verbs, under the parent's added entry "TakeOverRun, HandOverTips and DiscardTaskBranch carry D3 as core rules".
`internal/fabriccore`'s new `handover.go` holds `HandOverRule`, which answers each phase with a read request or an action list, and `HandOverVerdict`, which decides what the verb returns.
The engine keeps the teardown lock, every read, the error types and texts, the notifier and the runners (D2, D3, D4, D5).

**Facts and phases (D2).** `Snapshot` gains `HandOver HandOverFacts`.
`HandOverFacts` holds the request's slug, the entry's machine and time, the dropped intents, and which of the pair, the parent and the prime's records the request names.
It also holds the owed tip's facts, the parent branch's facts, and the tags the outcomes so far pushed.
The owed tip's facts are the records upstream, the tip the last transition names, the code branch, origin's tip, whether this repository holds the tip, each ancestry answer once read, and the tip the transition names after the push.
The parent branch's facts are its branch, tip and upstream, the commits ahead, the pair's tip, the run's own commits, and the one other commit's parent count once read.
`PhaseUnderLock` takes the slug's teardown lock with today's wait and refusal, wrapping `ErrPairPushRunning`, and holds it until the verb returns.
The rule asks each read in today's order and only when the earlier facts leave the answer open, so no path starts more git processes than today:
- With a pair, it reads `FieldOwedTip`: no upstream, no named tip, an origin already at the tip, or a tip this repository lacks settles it as nothing to push.
- `FieldOwedTipAncestry`, in `PhaseOrigin`, fetches origin's tip and asks whether origin holds the tip, then whether origin lags it, each only when asked.
  An absent origin branch skips the read.
- After the push, the reread `FieldOwedTipNamed` fetches the records branch and reads the tip its last transition names.
- Only when the request names both a pair and a parent, `FieldParentAhead` reads the parent branch's facts stepped as `parentAheadByOwnMergeOnly` reads them today, the one other commit's parents only when exactly one stands.
  A parent named without a pair runs no parent step, as today.

**Action list (D3).** The order is today's:
- The owed tip: an absent origin branch lists an `ActionRefCreate` of the code branch on origin at the tip, whose runner pushes with `PushCommit` and records `KindRemoteBranchUpdated`.
  An origin lagging the tip lists an `ActionRefMove` leased on origin's tip, whose runner runs `updateRemoteBranch` through `destroy.go`.
  A diverged origin lists nothing, and the engine logs it as today.
  Each list ends at the push; the runner calls `owedTipPushedHook` after it.
- After the reread, a records branch left with no upstream ends the owed-tip step with `TipPushed` false and nothing deleted or moved, as today.
  A tip the transition still names stands, and `TipPushed` is true.
  Otherwise a branch the push created lists an `ActionOwnerTag` of the tip and an `ActionRefDelete` of the branch on origin leased on the tip, so the tip is tagged and pushed before the delete.
  An origin branch the push moved lists an `ActionRefMove` back to origin's earlier tip, leased on the tip.
- The pair's archives: an `ActionOwnerArchive` of the code side, then of the records side, with uncommitted files committed off the tip.
- The parent: when only the run's own merge puts it ahead, an `ActionOwnerTag` of the parent's tip, then an `ActionParentReset` to its upstream under that tag, whose runner runs `resetKeepUnderArchive` through `destroy.go`.
  The own-merge answer is false when the parent branch has no local tip, no upstream, a tip equal to the upstream, or no commit beyond the upstream.
  Past those it holds when no commit beyond the upstream is foreign to the pair, or when exactly one is, and that one is the branch tip with more than one parent.
- The prime's records: an `ActionOwnerArchive` of the prime's records worktree, tagged for the run.
- An `ActionNoticePost` of the notice, worded by the rule over the slug, the machine, the tags pushed and the dropped intents, today's text and topic.
  Its runner posts through the request's notifier or the installed one, posts nothing with neither, and logs a failed post as today, so the post ends no list.
- An `ActionHandOverMarkWrite` last, after every tag landed, whose runner runs `WriteHandOverMark` with the entry's machine and time.
A failed action ends the list before the mark, so the next rejected push hands the run over again.

The new kinds and the widened one:
- `ActionOwnerTag` reads `Path`, `Ref` (the tag), `SHA` and `Message` (the side), and its runner runs `createTagAt` and then `pushArchiveTag`, recording `KindTagPushed` as today.
- `ActionParentReset` reads `Path`, `SHA` (the upstream) and `Ref` (the tag).
- `ActionNoticePost` reads `Message` (the line) and `Ref` (the topic).
- `ActionHandOverMarkWrite` reads `Ref` (the machine) and `Message` (the entry's time).
- `Action` gains `CommitUncommitted bool`, which `ActionOwnerArchive`'s comment now names: set, its runner archives a worktree holding uncommitted files at a commit of them made off the tip, as `archiveOwnerTip` does.
Every runner records exactly today's `Mutations` entries (D4); `HandOverResult` carries no mutation record, so the verb prints none.

**Verdict.** `HandOverVerdict` gives the tags, `TipPushed` and the stop.
The engine maps each stop to today's error:
- a failed pair archive, parent read, parent tag or reset, or prime-records archive wraps `ErrArchiveFailed` with today's "pair", "parent of" or "prime records of" text;
- a lease the owed tip's move lost returns today's text with its way forward, the next rejected push of the run handing it over again;
- a failed create returns its text with the same way forward;
- a failed delete or move back returns its text naming the given-up tip.

`trailerValue`, `lastTransitionCommit` and `lastTransitionCodeTip` stay in the engine: the code-tip, landing and push reads of other concerns call them too (D9).

Tests:
- `TestHandOverFlows`, `internal/fabriccore`'s new `handover_test.go`, tier0, about 0.1 seconds added to one tier0 run, walks the rule over made-up snapshots. Its rows pin:
  - each owed-tip answer and each unread fact: no upstream, no tip, origin at the tip, a tip this repository lacks, an absent origin, origin holding the tip, origin lagging it and a diverged origin;
  - each given-up answer: no upstream after the reread leaving origin as the push left it, stands, the created branch's tag before its delete, and the move back;
  - the pair's archives in side order with uncommitted files set;
  - the parent's own-merge answers: no local tip, no upstream, a tip equal to the upstream and nothing beyond the upstream, each with no tag and no reset;
    only the pair's own commits beyond the upstream, tagged and then reset;
    one merge tip, one non-merge tip, one merge commit that is not the tip, and two others;
  - a parent named without a pair, reading no parent fact;
  - the prime's records archive with no pair named;
  - the notice's wording for no tags, tags, and dropped intents with tags, posted before the mark;
  - the mark last, and a failed action at each step ending the flow with no mark;
  - each stop's verdict.
- `TestHandOverTips`, tier1, is the hand-over flow's seam test (D6).
  Its first row runs through `HandOverSnapshotForTest` and asserts the phases read and their facts, the owed tip's and the parent's, beside the end state it asserts today.
  That row gains a parent, built as `internal/pairteardown`'s `mergeIntoPrime` builds it.
  Before the hand-over it pushes the prime's code branch with `--set-upstream`, so the branch stands level with an upstream.
  It then merges the pair's code branch into the prime's code worktree with `git merge --no-ff`, and its request sets `Parent: d.hub.Location`.
  The row asserts a third owner tag at the merge commit on the code origin, a tag-push count and a tag list of three, and the prime's code branch reset level with its upstream.
  It is the tier1 test of `ActionParentReset` in `internal/fabricengine`.
  That row also installs the notifier and asserts the one notice posted, the posting no core row sees.
  It keeps the rows that pin a runner's git effect, each alone:
  - the uncommitted file under the code tag and the mark written after the tags;
  - the leased push;
  - the reset off origin;
  - the created branch;
  - the deleted created branch under its tag;
  - the refused tag push leaving no mark;
  - the prime's records tip tagged before the mark.

It deletes two rows, held elsewhere:
- `ADroppedPauseIntentPostsOneNoticeNamingTheMachineAndTheIntent`: `TestHandOverFlows`' notice rows hold its wording, and the first row holds the post.
- `ATagPushOriginRefusesForThePrimesRecordsTipLeavesNoMark`: `TestHandOverFlows`' failed prime-records archive row holds the exit before the mark, and the kept refused-tag-push row holds the archive runner's failure over git.

`internal/fabriccore/doc.go` gains the hand-over flow's paragraph.

**ImpactSummary:** `HandOverTips`'s signature, result, errors and notice stay, so `pairteardown` is unaffected. `handover.go` keeps its reads, the mark and the status readers, and loses its step order to the core's rule.
