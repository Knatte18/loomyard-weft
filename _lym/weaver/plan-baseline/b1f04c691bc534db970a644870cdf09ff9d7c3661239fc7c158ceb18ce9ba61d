# Card 6 — fabriccore-own-branch-rules

**Create:**
- `plan:internal/fabriccore#PairBranchOwn` -> `const PairBranchOwn PairBranchMode = "own"`
- `plan:internal/fabriccore#FieldPairOwnNames` -> `const FieldPairOwnNames Field = "pair_own_names"`
- `plan:internal/fabriccore#OwnBranchVerdict` -> `func OwnBranchVerdict(snapshot Snapshot) (branch string, refusal string)`
- `plan:internal/fabriccore#HostMergeFacts` -> `type HostMergeFacts struct`
- `plan:internal/fabriccore#HostMergeRecordRefusal` -> `func HostMergeRecordRefusal(verb string, record MergeRecord, facts HostMergeFacts) string`
- `plan:internal/fabriccore#HostConcludeRefusal` -> `func HostConcludeRefusal(record MergeRecord, mergeHeads []string, ownTip string) string`
- `plan:internal/fabriccore#ResetFloorFacts` -> `type ResetFloorFacts struct`
- `plan:internal/fabriccore#ResetFloorRefusal` -> `func ResetFloorRefusal(facts ResetFloorFacts) string`
- `plan:internal/fabriccore#HostStageRefusal` -> `func HostStageRefusal(gitlinks []string) string`
- `plan:internal/fabriccore#HostParentRefusal` -> `func HostParentRefusal(beam, parentBranch string) string`
- `plan:internal/fabriccore#HostResetHeadRefusal` -> `func HostResetHeadRefusal(head, ownName string) string`
- `plan:internal/fabriccore#HostResetFacts` -> `type HostResetFacts struct`
- `plan:internal/fabriccore#HostResetRefusal` -> `func HostResetRefusal(facts HostResetFacts) string`
- `plan:internal/fabriccore#HostRecordsPushRefusal` -> `func HostRecordsPushRefusal(head, recordsBranch string) string`
- `plan:internal/fabriccore#HostMergeFastForwards` -> `func HostMergeFastForwards(noFastForward, sourceDescendsFromTip bool) bool`
- `plan:internal/fabriccore#HostMergeMessage` -> `func HostMergeMessage(told, recorded, prepared, parent, own string) string`
- `plan:internal/fabriccore#HostLinkedGitFileRefusal` -> `func HostLinkedGitFileRefusal(links []string) string`
- `plan:internal/fabriccore_test#TestHostRunRules` -> `func TestHostRunRules(t *testing.T)`

**Edit:**
- `internal/fabriccore#PairBranchFacts`
- `internal/fabriccore#PairBranchRule`
- `internal/fabriccore_test#TestPairBranchFlow`

**Uses:**
- `internal/fabriccore#PairBranchMode`
- `internal/fabriccore#PairBranchVerdict`
- `internal/fabriccore#MergeRecord`
- `internal/fabriccore#MergeAbortRule`
- `internal/fabriccore#MergeContinueRule`
- `internal/fabriccore/doc.go`

**Intent:**
The rules the host runs decide by, with no git and no I/O, tested as tier0 rows (`PATTERN-fabric-core`).

Own branch from the slug alone (D6's step this part takes):
- `PairBranchFacts` gains `OwnNames []string`, the pair names (`PairBranchNames`) whose local code branch exists, in that order.
- In `PairBranchOwn` mode `PairBranchRule` asks `FieldPairOwnNames` alone, pre-lock, and never the task worktree's branch, so no HEAD read decides the branch.
- `OwnBranchVerdict` answers the one name when exactly one exists, and otherwise a refusal:
  none names the slug and the way forward of running the operation from a host shell, since the pair has no local branch;
  several names each and the same way forward, since the read cannot tell which branch is the pair's.
  `PairBranchVerdict` is unchanged for the other modes.

Merge record checks (D10), since `fabric-merge.json` lies in the records worktree's git dir, which the tent writes:
- `HostMergeFacts` holds `OwnTip` (the own branch's tip read by ref name) and `SourceOnParent` (whether the record's `WarpSource` is a tip of the parent branch merge-in merges, local or origin's, read on the host, or an ancestor of one).
- `HostMergeRecordRefusal` answers "" when the record may be acted on, and otherwise the refusal naming the rule:
  for `MergeVerbAbort`, a `WarpStart` that is not `OwnTip` refuses, since a legitimate abort's target is that tip (a fast-forwarded merge-in deletes its record in the same run, and `ConcludeMayHaveLanded` refuses once a side's head left its start);
  for `MergeVerbContinue`, a `WarpSource` that is not on the parent branch refuses, since it becomes the conclusion's second parent.
  Each refusal's way forward trusts nothing of the record: `HostMergeFacts` carries the own tip, and the refusal names the operator's recovery from a host shell,
  `git reset --hard <own tip>` in the worktree and the removal of `fabric-merge.json` from the records worktree's git dir, after which the merge task runs `lym fabric merge-in` again.
  It never names `lym fabric merge --abort`, whose in-process flow resets to the record's `WarpStart`, the value the host just refused.

The host conclude's merge-head check (D10):
`git commit` refuses when there is neither a `MERGE_HEAD` nor a staged change, while `commit-tree` makes a commit regardless, and `JudgeRecordedMergeGone` lets a checkout with no live merge and no tracked change pass.
`HostConcludeRefusal` answers "" when mergeHeads is exactly the record's `WarpSource`, and otherwise the refusal that the recorded merge is no longer in progress, with `HostMergeRecordRefusal`'s host-shell way forward to ownTip.

The host merge's two choices (D10):
- `HostMergeFastForwards` answers true when the source descends from the own tip and the merge start asked for no merge commit.
- `HostMergeMessage` answers the first non-empty of told (the caller's), recorded (the merge record's) and prepared (the admin dir's `MERGE_MSG`), and otherwise `Merge branch '<parent>' into <own>`.

The linked git file (the decision record's added entry "Host git writes no reflog and follows no planted link"):
`HostLinkedGitFileRefusal` refuses a non-empty list of git files that are links, naming them, their removal from a host shell, and a retry.

The ref-moving reset's floor (D7, with the floor its caller supplies, per the decision record's added entry "ResetMoving takes its floor from the caller"):
- `ResetFloorFacts` holds `Target`, `Floor` (empty when the caller supplies none), `OriginTip` (empty when origin holds no branch of that name or origin was not read), `TargetHoldsFloor`, `TargetHoldsOrigin` and `OriginReadErr string`.
- `ResetFloorRefusal` answers "" or the refusal:
  with no floor it answers "" whatever else the facts hold, since the host then reads no origin (card 7): the webster-reset run rewinds below the pushed tip by design and keeps its own origin check (card 12);
  with a floor, a failed origin read refuses, naming a retry and, while origin stays unreachable, the operator's reset from a host shell;
  a floor the target does not contain refuses; an origin tip the target does not contain refuses.
  The host reads no origin while the hub's push skip is set, so there `OriginTip` is empty and the floor alone counts.

The host runs' other refusals, each decided here from facts the engine reads and each answering "" when nothing refuses:
- `HostStageRefusal` refuses a non-empty list of gitlinks under a stage's pathspecs, naming them, staging the other paths by name as the way forward (D7's Bound),
  and, for a conflicted gitlink a merge must stage, the operator's merge from a host shell.
- `HostParentRefusal` refuses a host merge-in whose origin records name no beam or whose beam's record names no parent branch, naming the operator's merge of the parent branch from a host shell,
  since such a task was not filed by `lym beam merge-parent` and no tented step can learn its parent.
- `HostResetHeadRefusal` takes the admin dir's `HEAD` content and refuses unless it is `ref: refs/heads/<ownName>`, naming `git switch <ownName>` in the worktree.
- `HostResetFacts` holds `Target`, `OwnName`, `TargetOnOwn` (whether target is the own branch's tip or an ancestor of it) and `OriginOnly` (the commits origin's branch holds that the own tip lacks).
  `HostResetRefusal` refuses a target off the own branch, naming the operator's `lym webster reset --to report-head` from a host shell,
  and a non-empty `OriginOnly`, naming the commits and the operator's way forward from a host shell:
  a `git merge --strategy ours` of origin's branch in the worktree, unless those commits may be another session's, then `lym webster reset --to report-head`;
  never the in-worktree merge, which the shim refuses.
- `HostRecordsPushRefusal` takes the branch the records worktree's HEAD names ("" when detached) and refuses unless it is recordsBranch, naming both and the pair's next push from a host shell.

`TestPairBranchFlow` gains rows for the own mode: no local name refuses, one names it, two refuse naming both, and a task worktree on an unrelated branch never enters the read.
`TestHostRunRules`, tier0, in `fabriccore_test`, holds the record-check rows (abort at the own tip, abort with a rewritten older `WarpStart`, continue with the source on the parent, continue with a foreign source),
the conclude rows (the source as the one merge head, no merge head, another head, two heads)
the floor rows (no floor with an origin read failed and an origin tip not held, floor held, floor not held, origin not held, origin read failed),
the fast-forward rows (a descending source, the same asked for a merge commit, a diverged source),
the message rows (one for each of the four sources winning),
the linked-git-file rows (a link, none)
and, for each of the host runs' other refusals, a row that refuses and a row that passes, `HostResetRefusal` refusing once on each of its two facts.
Both add about 0.1 seconds to a tier0 run.

**ImpactSummary:** One struct field and one mode branch in `PairBranchRule`; the existing modes read the same fields, so every current caller of the pair-branch read answers as before.

**Commit:** 6: Add fabriccore's own-branch and host-run rules
