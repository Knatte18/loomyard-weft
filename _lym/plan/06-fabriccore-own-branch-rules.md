# Card 6 — fabriccore-own-branch-rules

**Create:**
- `plan:internal/fabriccore#PairBranchOwn` -> `const PairBranchOwn PairBranchMode = "own"`
- `plan:internal/fabriccore#FieldPairOwnNames` -> `const FieldPairOwnNames Field = "pair_own_names"`
- `plan:internal/fabriccore#OwnBranchVerdict` -> `func OwnBranchVerdict(snapshot Snapshot) (branch string, refusal string)`
- `plan:internal/fabriccore#HostMergeFacts` -> `type HostMergeFacts struct`
- `plan:internal/fabriccore#HostMergeRecordRefusal` -> `func HostMergeRecordRefusal(verb string, record MergeRecord, facts HostMergeFacts) string`
- `plan:internal/fabriccore#ResetFloorFacts` -> `type ResetFloorFacts struct`
- `plan:internal/fabriccore#ResetFloorRefusal` -> `func ResetFloorRefusal(facts ResetFloorFacts) string`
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
- `HostMergeFacts` holds `OwnTip` (the own branch's tip read by ref name), `ParentTip` (the tip of the parent branch merge-in merges, read on the host) and `SourceOnParent` (whether the record's `WarpSource` is `ParentTip` or an ancestor of it).
- `HostMergeRecordRefusal` answers "" when the record may be acted on, and otherwise the refusal naming the rule:
  for `MergeVerbAbort`, a `WarpStart` that is not `OwnTip` refuses, since a legitimate abort's target is that tip (a fast-forwarded merge-in deletes its record in the same run, and `ConcludeMayHaveLanded` refuses once a side's head left its start);
  for `MergeVerbContinue`, a `WarpSource` that is not on the parent branch refuses, since it becomes the conclusion's second parent.
  Each refusal's way forward trusts nothing of the record: `HostMergeFacts` carries the own tip, and the refusal names the operator's recovery from a host shell,
  `git reset --hard <own tip>` in the worktree and the removal of `fabric-merge.json` from the records worktree's git dir, after which the merge task runs `lym fabric merge-in` again.
  It never names `lym fabric merge --abort`, whose in-process flow resets to the record's `WarpStart`, the value the host just refused.

The ref-moving reset's floor (D7, with the floor its caller supplies, as the parent confirmed):
- `ResetFloorFacts` holds `Target`, `Floor` (empty when the caller supplies none), `OriginTip` (empty when origin holds no branch of that name or origin was not read), `TargetHoldsFloor`, `TargetHoldsOrigin` and `OriginReadErr string`.
- `ResetFloorRefusal` answers "" or the refusal:
  with no floor it answers "" whatever else the facts hold, since the host then reads no origin (card 7): the webster-reset run rewinds below the pushed tip by design and keeps its own origin check (card 12);
  with a floor, a failed origin read refuses, naming a retry and, while origin stays unreachable, the operator's reset from a host shell;
  a floor the target does not contain refuses; an origin tip the target does not contain refuses.
  The host reads no origin while the hub's push skip is set, so there `OriginTip` is empty and the floor alone counts.

`TestPairBranchFlow` gains rows for the own mode: no local name refuses, one names it, two refuse naming both, and a task worktree on an unrelated branch never enters the read.
`TestHostRunRules`, tier0, in `fabriccore_test`, holds the record-check rows (abort at the own tip, abort with a rewritten older `WarpStart`, continue with the source on the parent, continue with a foreign source)
and the floor rows (no floor with an origin read failed and an origin tip not held, floor held, floor not held, origin not held, origin read failed).
Both add about 0.1 seconds to a tier0 run.

**ImpactSummary:** One struct field and one mode branch in `PairBranchRule`; the existing modes read the same fields, so every current caller of the pair-branch read answers as before.

**Commit:** 6: Add fabriccore's own-branch, merge-record and reset-floor rules
