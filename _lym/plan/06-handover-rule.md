# Card 6 — handover-rule

**Create:**
- `plan:internal/fabriccore#OwedTipFacts` -> `type OwedTipFacts struct`
- `plan:internal/fabriccore#OwedTipVerdict` -> `type OwedTipVerdict string`
- `plan:internal/fabriccore#JudgeOwedTip` -> `func JudgeOwedTip(facts OwedTipFacts) OwedTipVerdict`
- `plan:internal/fabriccore#JudgeGivenUpTip` -> `func JudgeGivenUpTip(originAbsent bool, named, tip string) OwedTipVerdict`
- `plan:internal/fabriccore#ParentMergeOthers` -> `func ParentMergeOthers(ahead, own []string) []string`
- `plan:internal/fabriccore#ParentAheadByOwnMerge` -> `func ParentAheadByOwnMerge(others []string, tip string, parentCount int) bool`
- `plan:internal/fabriccore#HandOverNotice` -> `func HandOverNotice(slug, machine string, tags, dropped []string) fabriclayout.PushNotice`
- `plan:internal/fabriccore_test#TestJudgeOwedTip` -> `func TestJudgeOwedTip(t *testing.T)`
- `plan:internal/fabriccore_test#TestParentAheadByOwnMerge` -> `func TestParentAheadByOwnMerge(t *testing.T)`
- `plan:internal/fabriccore_test#TestHandOverNotice` -> `func TestHandOverNotice(t *testing.T)`

**Edit:**
- `internal/fabricengine#pushOwedCodeTip`
- `internal/fabricengine#parentAheadByOwnMergeOnly`
- `internal/fabricengine#HandOverTips`
- `internal/fabricengine_test#TestHandOverTips`

**Delete:**
- `internal/fabricengine#handOverNotice`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#lastTransitionCodeTip`
- `internal/fabricengine#holdsCommit`
- `internal/fabricengine#deleteGivenUpCodeBranch`
- `internal/fabricengine#archiveParentMerge`
- `internal/fabricengine#SetOwedTipPushedHookForTest`
- `internal/fabricengine#SetArchiveTagPushHookForTest`

**Intent:** Move the hand-over's decisions into `internal/fabriccore`'s new `handover.go`. The decisions are whether the owed code tip is pushed, what follows a tip given up meanwhile, whether the parent branch is ahead by the run's own merge alone, and the wording of the notice. The engine keeps every read, lock, push and archive (D2, D3, D4).

**The owed tip.** `OwedTipFacts` holds the tip the last transition names, origin's tip, whether the repository holds the tip, and whether each ancestry answer was read and what it is.
`JudgeOwedTip` answers in today's order and asks for a read only when the earlier facts leave it open: no tip, an origin already at the tip, or a tip this repository lacks is "none"; an absent origin branch is "create"; an origin holding the tip is "none"; an origin lagging the tip is "move"; a diverged origin is "diverged", which the engine logs as today and pushes nothing for.
After the push and the records branch's re-read, `JudgeGivenUpTip` answers "stands" when the transition still names the tip, "delete" for a branch the push created and "move back" otherwise.
`pushOwedCodeTip` runs the read each answer names and the step it settles on, through `updateRemoteBranch`, `PushCommit` and `deleteGivenUpCodeBranch` as today, with today's errors and the lease's way forward.

**The parent branch.** `ParentMergeOthers` returns the commits of `ahead` not in `own`, in order.
`ParentAheadByOwnMerge` is true for none, and for exactly one that is the branch tip with more than one parent.
`parentAheadByOwnMergeOnly` reads the parents of the one other commit only when there is exactly one, as today.

**The notice.** `HandOverNotice` is today's `handOverNotice` text and topic over plain values.
`HandOverTips` passes the slug, the entry's machine, the tags and the dropped intents.

`trailerValue`, `lastTransitionCommit` and `lastTransitionCodeTip` stay in the engine: the code-tip, landing and push reads of other concerns call them too (D9).

Tests, `internal/fabriccore`'s new `handover_test.go`, tier0, about 0.05 seconds added to one tier0 run:
- `TestJudgeOwedTip` has a row per answer and per unread fact, and a row per given-up answer.
- `TestParentAheadByOwnMerge` has rows for none, one merge tip, one non-merge tip, one merge commit that is not the tip, and two others.
- `TestHandOverNotice` has rows for no tags, tags, and dropped intents with tags.

`TestHandOverTips` keeps the rows that pin git effects, each alone:
- the uncommitted file under the code tag and the mark written after the tags;
- the leased push;
- the reset off origin;
- the created branch;
- the deleted created branch under its tag;
- the refused tag push leaving no mark;
- the prime's records tip tagged before the mark;
- the refused tag push of the prime's records tip, the one row of that archive's own failure exit before the mark.

It deletes one row, held elsewhere:
- `ADroppedPauseIntentPostsOneNoticeNamingTheMachineAndTheIntent`: `TestHandOverNotice` holds its wording.
  The first row now installs the notifier and asserts the one notice posted, the posting no core row sees.

**ImpactSummary:** Three unexported engine members of `handover.go` ask the core and one moves there; `HandOverTips`'s signature, result, errors and notice stay, so `pairteardown` is unaffected.
