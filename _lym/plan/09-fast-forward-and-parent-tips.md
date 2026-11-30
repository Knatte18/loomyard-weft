# Card 9 — fast-forward-and-parent-tips

**Create:**
- `plan:internal/fabriccore#FastForwardFacts` -> `type FastForwardFacts struct`
- `plan:internal/fabriccore#FieldFastForwardRecord` -> `const FieldFastForwardRecord Field = "fast_forward_record"`
- `plan:internal/fabriccore#FieldFastForwardOrigin` -> `const FieldFastForwardOrigin Field = "fast_forward_origin"`
- `plan:internal/fabriccore#ActionWeftPull` -> `const ActionWeftPull ActionKind = "weft_pull"`
- `plan:internal/fabriccore#ActionResetHard` -> `const ActionResetHard ActionKind = "reset_hard"`
- `plan:internal/fabriccore#FastForwardRule` -> `func FastForwardRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#FastForwardVerdict` -> `func FastForwardVerdict(snapshot Snapshot) fabriclayout.FastForwardRefusal`
- `plan:internal/fabriccore#ParentTipFacts` -> `type ParentTipFacts struct`
- `plan:internal/fabriccore#ParentRelationNext` -> `func ParentRelationNext(facts ParentTipFacts) (relation fabriclayout.ParentRelation, readNext string)`
- `plan:internal/fabriccore_test#TestFastForwardAndParentTips` -> `func TestFastForwardAndParentTips(t *testing.T)`
- `plan:internal/fabricengine#Fabric.runFastForward` -> `func (f *Fabric) runFastForward(opts SyncOptions) (fabriccore.Snapshot, fabriclayout.FastForwardResult, error)`
- `plan:internal/fabricengine#FastForwardPairSnapshotForTest` -> `func FastForwardPairSnapshotForTest(f *Fabric, opts SyncOptions) (fabriccore.Snapshot, fabriclayout.FastForwardResult, error)`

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
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine/doc.go`

**Intent:** Move the parent tips' rules into `internal/fabriccore`: `FastForwardPair` becomes a core flow run by `runRule`, and `ReadParentTips`' relation a core judge (D2, D3, D6, Delivers "parenttips").

**Fast-forward.** `FastForwardRule`:

1. With no phase read, it asks `PhasePreLock` for `FieldFastForwardRecord`, whether a fabric merge record exists on the pair; one that exists answers nothing, and `FastForwardVerdict` reports `FastForwardMergeInProgress`.
2. It asks `PhaseOrigin` for `FieldFastForwardOrigin`: the engine fetches the code side, reads its tracked dirtiness, and, when clean, the upstream SHA, the local HEAD and whether HEAD is an ancestor of the upstream, into `FastForwardFacts`.
   A fetch or read error is returned as today's error, unwrapped.
3. A dirty worktree answers nothing with `FastForwardDirty`, and a head that is not an ancestor with `FastForwardNotFastForward`.
4. Otherwise it lists `ActionWeftPull` (skipped when `FastForwardFacts.SkipGit`), then `ActionResetHard` with `SHA` the upstream.

`ActionWeftPull`'s runner is today's `fastForwardWeft`, which logs every failure and returns nil, so the code side always follows, as today.
`ActionResetHard`'s runner calls `Fabric.ResetHard`, so `destroy.go`'s guards run at execution (D4), then `recordWarpAdvance` and `fireTookIn`, as today.
`Fabric.runFastForward` drives the rule and returns the snapshot it ended on beside the result; `FastForwardPair` calls it and returns `FastForwardResult{Refusal}` with a nil error on a refusal, the reset's error on a failed reset, and `NewHead` the upstream when the flow ends done, keeping its doc comment and its mutation entries.
`FastForwardPairSnapshotForTest`, in `export_test.go`, returns what `runFastForward` returns.
`FastForwardFacts` holds `SkipGit`, `RecordExists`, `Dirty`, `Upstream`, `Head`, `FastForward` and the read flags; the snapshot's new `FastForward` field carries it.

**Parent tips.** `ParentRelationNext` answers `ReadParentTips`' relation from `ParentTipFacts` (`Local`, `Upstream`, `HasUpstream`, `Behind` and `Ahead` with read flags):
no upstream is `ParentNoUpstream`; equal tips are `ParentEqual`; otherwise it names `"behind"` as the read to make next, then `ParentBehind` when local is an ancestor, then `"ahead"`, then `ParentAhead` or `ParentDiverged`.
The engine makes each ancestry read only when asked, as today, with today's error wording per read.

**Tests.**
`TestFastForwardAndParentTips` (tier0, parallel) walks `FastForwardRule` through `checkFlow`, with rows for the record asked first, a record refusing, the origin read asked next, dirty and not-fast-forward refusing, the weft pull then the reset listed, the skipped weft pull, a failed reset ending the list, and the verdict of each; and `ParentRelationNext` with one row per answer.
It adds about 0.05 seconds to a tier0 run.

`TestFastForwardPair_MovesBehindPairToUpstream` becomes the flow's seam test (D6): its first row runs through `FastForwardPairSnapshotForTest` and asserts the phases read (`pre_lock` then `origin`), the facts read on the real pair (upstream, head, clean, a fast-forward), and the printed mutation entries as a literal list written against today's code, beside its end-state assertions.
`TestFastForwardPair_WeftWithoutUpstreamStillMovesCodeSide` stays, the one test of a pair whose records side has no upstream.
`TestFastForwardPair_RefusalsLeavePairUnmovedWithNilError` stays: it alone pins on a real pair that each refusal's engine read is wired, a force-pushed upstream included, which needs the fetch before the ancestry read, and that a refusal returns a nil error and an empty mutation record.
`TestReadParentTips` keeps the rows that pin an engine read, a behind branch and a diverged one, which between them reach both ancestry reads, an upstream push unseen without a fetch, which pins the `fetch` flag, and a local-only branch with no upstream, which pins the upstream read; its equal and ahead rows are held by the core table and go.

**ImpactSummary:** `FastForwardPair` and `ReadParentTips` keep their signatures and results for their callers in `landingshed`, `battencli`, `beamcli` and `loomcli`; one tier1 test shrinks and one gains the flow's snapshot assertions.

**Commit:** 9: fabric: move the fast-forward and parent-tip rules into the core
