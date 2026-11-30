# Card 9 — fast-forward-and-parent-tips

**Create:**
- `plan:internal/fabriccore#FastForwardFacts` -> `type FastForwardFacts struct`
- `plan:internal/fabriccore#FieldFastForwardRecord` -> `const FieldFastForwardRecord Field = "fast_forward_record"`
- `plan:internal/fabriccore#FieldFastForwardOrigin` -> `const FieldFastForwardOrigin Field = "fast_forward_origin"`
- `plan:internal/fabriccore#FastForwardRule` -> `func FastForwardRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#FastForwardVerdict` -> `func FastForwardVerdict(snapshot Snapshot) fabriclayout.FastForwardRefusal`
- `plan:internal/fabriccore#ParentTipFacts` -> `type ParentTipFacts struct`
- `plan:internal/fabriccore#FieldParentTips` -> `const FieldParentTips Field = "parent_tips"`
- `plan:internal/fabriccore#FieldParentTipBehind` -> `const FieldParentTipBehind Field = "parent_tip_behind"`
- `plan:internal/fabriccore#FieldParentTipAhead` -> `const FieldParentTipAhead Field = "parent_tip_ahead"`
- `plan:internal/fabriccore#ParentTipsRule` -> `func ParentTipsRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#ParentTipsVerdict` -> `func ParentTipsVerdict(snapshot Snapshot) fabriclayout.ParentRelation`
- `plan:internal/fabriccore_test#TestFastForwardAndParentTips` -> `func TestFastForwardAndParentTips(t *testing.T)`
- `plan:internal/fabricengine#Fabric.runFastForward` -> `func (f *Fabric) runFastForward(opts SyncOptions) (fabriccore.Snapshot, fabriclayout.FastForwardResult, error)`
- `plan:internal/fabricengine#FastForwardPairSnapshotForTest` -> `func FastForwardPairSnapshotForTest(f *Fabric, opts SyncOptions) (fabriccore.Snapshot, fabriclayout.FastForwardResult, error)`
- `plan:internal/fabricengine#ReadParentTipsSnapshotForTest` -> `func ReadParentTipsSnapshotForTest(f *Fabric, fetch bool) (fabriccore.Snapshot, error)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Fabric.FastForwardPair`
- `internal/fabricengine#Fabric.fastForwardWeft`
- `internal/fabricengine#Fabric.ReadParentTips`
- `internal/fabricengine_test#TestReadParentTips`
- `internal/fabricengine_test#TestFastForwardPair_MovesBehindPairToUpstream`

**Uses:**
- `plan:internal/fabriccore#ActionWeftPull`
- `plan:internal/fabriccore#ActionResetHard`
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine/doc.go`

**Intent:** Move the parent tips' rules into `internal/fabriccore`: `FastForwardPair` and `ReadParentTips` each become a core flow run by `runRule` (D2, D3, D6, Delivers "parenttips", the parent's added entry "Plan keeps D2 and D3 rule shape for every verb").

**Fast-forward.** `FastForwardRule`:

1. With no phase read, it asks `PhasePreLock` for `FieldFastForwardRecord`, whether a fabric merge record exists on the pair; one that exists answers nothing, and `FastForwardVerdict` reports `FastForwardMergeInProgress`.
2. It asks `PhaseOrigin` for `FieldFastForwardOrigin`: the engine fetches the code side, reads its tracked dirtiness, and, when clean, the upstream SHA, the local HEAD and whether HEAD is an ancestor of the upstream, into `FastForwardFacts`.
   A fetch or read error is returned as today's error, unwrapped.
3. A dirty worktree answers nothing with `FastForwardDirty`, and a head that is not an ancestor with `FastForwardNotFastForward`.
4. Otherwise it lists `ActionWeftPull` (skipped when `FastForwardFacts.SkipGit`), then `ActionResetHard` with `SHA` the upstream.

`ActionWeftPull` and `ActionResetHard` are card 7's kinds; this flow registers runners of its own for them.
`ActionWeftPull`'s runner here is today's `fastForwardWeft`, which logs every failure and returns nil, so the code side always follows, as today.
`ActionResetHard`'s runner calls `Fabric.ResetHard`, so `destroy.go`'s guards run at execution (D4), then `recordWarpAdvance` and `fireTookIn`, as today.
`Fabric.runFastForward` drives the rule and returns the snapshot it ended on beside the result; `FastForwardPair` calls it and returns `FastForwardResult{Refusal}` with a nil error on a refusal, the reset's error on a failed reset, and `NewHead` the upstream when the flow ends done, keeping its doc comment and its mutation entries.
`FastForwardPairSnapshotForTest`, in `export_test.go`, returns what `runFastForward` returns.
`FastForwardFacts` holds `SkipGit`, `RecordExists`, `Dirty`, `Upstream`, `Head`, `FastForward` and the read flags; the snapshot's new `FastForward` field carries it.

**Parent tips.** `ParentTipFacts`, the snapshot's new `ParentTips` field, holds `Local`, `Upstream`, `HasUpstream`, `Behind` and `Ahead` with read flags.
`ParentTipsRule` asks `FieldParentTips` first, the fetch when the caller asks for one, then the local tip and the upstream; it asks `PhaseOrigin` when the caller fetches and `PhasePreLock` otherwise, and takes no lock, as today.
No upstream or equal tips answer nothing more; otherwise it asks `FieldParentTipBehind`, whether local is an ancestor of the upstream, and, when it is not, `FieldParentTipAhead`, whether the upstream is an ancestor of local.
The two names keep clear of the hand-over flow's `FieldParentAhead`, which already exists in `internal/fabriccore`.
`ParentTipsVerdict` returns `ParentNoUpstream`, `ParentEqual`, `ParentBehind`, `ParentAhead` or `ParentDiverged` from the facts read.
The engine makes each ancestry read only when the rule asks, as today, with today's error wording per read, and `ReadParentTips` keeps its signature and result.
`ReadParentTipsSnapshotForTest`, in `export_test.go`, returns the snapshot the flow ended on.

**Tests.**
`TestFastForwardAndParentTips` (tier0, parallel) walks `FastForwardRule` through `checkFlow`, with rows for the record asked first, a record refusing, the origin read asked next, dirty and not-fast-forward refusing, the weft pull then the reset listed, the skipped weft pull, a failed reset ending the list, and the verdict of each; and `ParentTipsRule` through `checkFlow`, with rows for the tips asked first in each phase, no upstream and equal tips asking nothing more, the behind read asked next, the ahead read asked only when local is not an ancestor, and `ParentTipsVerdict` with one row per relation.
It adds about 0.05 seconds to a tier0 run.

`TestFastForwardPair_MovesBehindPairToUpstream` becomes the flow's seam test (D6): its first row runs through `FastForwardPairSnapshotForTest` and asserts the phases read (`pre_lock` then `origin`), the facts read on the real pair (upstream, head, clean, a fast-forward), and the printed mutation entries as a literal list written against today's code, beside its end-state assertions.
`TestFastForwardPair_WeftWithoutUpstreamStillMovesCodeSide` stays, the one test of a pair whose records side has no upstream.
`TestFastForwardPair_RefusalsLeavePairUnmovedWithNilError` stays: it alone pins on a real pair that each refusal's engine read is wired, a force-pushed upstream included, which needs the fetch before the ancestry read, and that a refusal returns a nil error and an empty mutation record.
`TestReadParentTips` keeps the rows that pin an engine read, a behind branch and a diverged one, which between them reach both ancestry reads, an upstream push unseen without a fetch, which pins the `fetch` flag, and a local-only branch with no upstream, which pins the upstream read; its equal and ahead rows are held by the core table and go.
Its diverged row is the parent-tips flow's seam test (D6): it runs through `ReadParentTipsSnapshotForTest` and asserts the tips, the behind read and the ahead read on the real pair, beside the relation.

**ImpactSummary:** `FastForwardPair` and `ReadParentTips` keep their signatures and results for their callers in `landingshed`, `battencli`, `beamcli` and `loomcli`; one tier1 test shrinks and one gains the flow's snapshot assertions.

**Commit:** 9: fabric: run the fast-forward and the parent-tips read as core flows
