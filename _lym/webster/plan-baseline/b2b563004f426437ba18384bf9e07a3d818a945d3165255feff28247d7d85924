# Card 7 — pull-verdicts

**Create:**
- `plan:internal/fabriccore#PullFacts` -> `type PullFacts struct`
- `plan:internal/fabriccore#PullOutcome` -> `type PullOutcome struct`
- `plan:internal/fabriccore#FieldPullOpening` -> `const FieldPullOpening Field = "pull_opening"`
- `plan:internal/fabriccore#FieldWeftUpstream` -> `const FieldWeftUpstream Field = "weft_upstream"`
- `plan:internal/fabriccore#FieldWeftStops` -> `const FieldWeftStops Field = "weft_stops"`
- `plan:internal/fabriccore#FieldWeftFetch` -> `const FieldWeftFetch Field = "weft_fetch"`
- `plan:internal/fabriccore#FieldWeftSides` -> `const FieldWeftSides Field = "weft_sides"`
- `plan:internal/fabriccore#FieldWeftBranch` -> `const FieldWeftBranch Field = "weft_branch"`
- `plan:internal/fabriccore#FieldWeftDirty` -> `const FieldWeftDirty Field = "weft_dirty"`
- `plan:internal/fabriccore#FieldWeftEnded` -> `const FieldWeftEnded Field = "weft_ended"`
- `plan:internal/fabriccore#FieldWarpFetch` -> `const FieldWarpFetch Field = "warp_fetch"`
- `plan:internal/fabriccore#FieldWarpOwed` -> `const FieldWarpOwed Field = "warp_owed"`
- `plan:internal/fabriccore#FieldWarpDirty` -> `const FieldWarpDirty Field = "warp_dirty"`
- `plan:internal/fabriccore#FieldWarpFastForward` -> `const FieldWarpFastForward Field = "warp_fast_forward"`
- `plan:internal/fabriccore#FieldWarpRewrite` -> `const FieldWarpRewrite Field = "warp_rewrite"`
- `plan:internal/fabriccore#FieldWarpPrime` -> `const FieldWarpPrime Field = "warp_prime"`
- `plan:internal/fabriccore#FieldWarpBranch` -> `const FieldWarpBranch Field = "warp_branch"`
- `plan:internal/fabriccore#FieldWarpUnreached` -> `const FieldWarpUnreached Field = "warp_unreached"`
- `plan:internal/fabriccore#FieldWarpIndex` -> `const FieldWarpIndex Field = "warp_index"`
- `plan:internal/fabriccore#FieldWarpAnchor` -> `const FieldWarpAnchor Field = "warp_anchor"`
- `plan:internal/fabriccore#ActionWeftPull` -> `const ActionWeftPull ActionKind = "weft_pull"`
- `plan:internal/fabriccore#ActionRecordsReplay` -> `const ActionRecordsReplay ActionKind = "records_replay"`
- `plan:internal/fabriccore#ActionResetHard` -> `const ActionResetHard ActionKind = "reset_hard"`
- `plan:internal/fabriccore#ActionIndexRebuild` -> `const ActionIndexRebuild ActionKind = "index_rebuild"`
- `plan:internal/fabriccore#ActionReanchorCommit` -> `const ActionReanchorCommit ActionKind = "reanchor_commit"`
- `plan:internal/fabriccore#PullRule` -> `func PullRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#PullVerdict` -> `func PullVerdict(snapshot Snapshot) PullOutcome`
- `plan:internal/fabriccore_test#TestPullFlow` -> `func TestPullFlow(t *testing.T)`
- `plan:internal/fabricengine#Fabric.runPull` -> `func (f *Fabric) runPull(rec *Mutations, opts SyncOptions) (fabriccore.Snapshot, fabriclayout.PullResult, error)`
- `plan:internal/fabricengine#PullSnapshotForTest` -> `func PullSnapshotForTest(f *Fabric, opts SyncOptions) (fabriccore.Snapshot, fabriclayout.PullResult, error)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Fabric.Pull`
- `internal/fabricengine#primeAheadByOwedTips`
- `internal/fabricengine_test#TestPull_AbortsOnUnpushedPlusDiverged`
- `internal/fabricengine_test#TestPull_WeftDivergedAndWarpFetchFails_PartialError`
- `internal/fabricengine_test#TestPull_WeftDivergedWarpAdvancesCleanly`
- `internal/fabricengine_test#TestPull_UpstreamAnchorStopRunsInTheAnchoredDir`
- `internal/fabricengine_test#TestPull_ReflogJudgesUnpushedAndRewinds`

**Delete:**
- `internal/fabricengine#Fabric.pullWeftArm`
- `internal/fabricengine#Fabric.settleUnmovedWeft`
- `internal/fabricengine#Fabric.pullWarpArm`
- `internal/fabricengine#Fabric.refuseUnsafeRewrite`
- `internal/fabricengine#Fabric.reanchorAfterRewrite`

**Uses:**
- `internal/fabriccore#RefuseUnsupplied`
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine#replayWeft`
- `internal/fabricengine#Fabric.lockWeftForReplay`
- `plan:internal/fabriccore#EndedSetNext`
- `plan:internal/fabriccore#FieldEndedTip`
- `plan:internal/fabriccore#FieldEndedHistory`
- `internal/fabricengine#classifyRewrite`
- `internal/fabricengine#reachableAnchor`
- `internal/fabricengine/doc.go`

**Intent:** Run `Fabric.Pull` as one core flow through `runRule`, with a phase request for each read today's code makes between two decisions and an action kind for each effect (D2, D3, D6, the parent's added entry "Plan keeps D2 and D3 rule shape for every verb").
`Fabric.Pull`'s reads, locks, guards, errors, `PartialPullError` stages and mutation entries are unchanged (D4, D5).

**Facts.** `PullFacts`, the snapshot's new `Pull` field, holds `SkipGit`, handed in, and what each field reads, with a flag per read:
the merge record's presence; the weft's namespace and upstream; its move-record and empty-marker stops; its fetch, origin tip and upstream anchor stop; its upstream, head and the commits each side lacks; its branch and dirty paths; the ended set;
the warp fetch with its transport cause, its upstream and head; the owed-landings answer; warp's dirtiness; the fast-forward answer; the rewrite kind and dropped commits; whether the pair is the prime; warp's branch; the first unreached local commit; the correspondence index's entries; and the surviving anchor.
A read error the pull returns today is kept with the field that met it, so the verdict maps it to today's error and stage.

**The rule.** `PullRule`:

1. With no phase read, it asks `PhasePreLock` for `FieldSeams` and refuses through `RefuseUnsupplied(snapshot, SeamRunRecordPaths)`, card 5's refusal, now the flow's first answer.
   With `SkipGit` set it then answers nothing.
   Otherwise it asks `PhasePreLock` for `FieldPullOpening`; a merge record answers nothing, and the verdict names today's `*ErrMergeInProgress`.
2. The weft arm asks `PhasePreLock` for `FieldWeftUpstream`: the records store's namespace (`originNamespaceAt`, whose error is returned as today) and whether the weft has an upstream.
   A failed probe is warned past, the weft not pulled, and no upstream counts as pulled; either goes on to the warp arm.
3. It asks `PhasePreLock` for `FieldWeftStops`: the move record (`moveRecordStop`) and, only with no standing move record, the empty own marker (`emptyMarkerStop`), as today.
   A standing move record, and failing that an empty own marker, asks `FieldWeftBranch` and ends the flow with the anchor stop, with no `FieldWeftFetch`, so warp is not touched.
   Only with neither stop does it ask `PhaseOrigin` for `FieldWeftFetch`: the records fetch, which is warned past when it fails, and, after a fetch, origin's tip and the upstream anchor stop (`upstreamAnchorStop`).
   An upstream anchor stop does the same: it asks `FieldWeftBranch` and ends the flow with the anchor stop.
4. It lists `ActionWeftPull` (`Path` the weft).
   Its runner samples the weft's tip, runs `PullWeft` and records `KindRepoAdvanced` when the tip moved, as `pullWeftArm` does; a done pull counts as pulled.
5. A failed weft pull asks `FieldWeftSides`, whose read error is joined with the pull's, as today.
   No upstream or nothing behind is warned past; otherwise it asks `FieldWeftBranch`.
   Nothing ahead asks `FieldWeftDirty`: no dirty path is warned past, and a dirty path is the dirty stop.
6. Something ahead asks `FieldWeftEnded`: the hub location, whose error is returned as today, and what `weftEndedByOrigin` reads before its ended-set read, the Bolt checkout and origin's Bolt tip, the run slugs the ahead commits touch through `weftRunSlug`, the run ledger and the created stamps.
   With a slug found, it asks `FieldEndedTip` and `FieldEndedHistory` as card 5's `EndedSetNext` names them, until it answers done.
   It then lists `ActionRecordsReplay` (`Store` the records store, `Path` the weft, `Ref` the upstream), whose runner takes the push lock and the weft write lock through `lockWeftForReplay`, runs `replayWeft`, card 6's flow, and releases both, keeping the replay's outcome in the facts.
   So the two locks are held for the replay alone, taken after the ended read and released before the warp arm, as today (D4).
   A done replay counts as pulled; `OutcomeReplayConflict` is the conflict stop; `OutcomeReplayDirty` asks `FieldWeftDirty` and is the dirty stop; any other failure ends the flow with its error, before the warp arm, as today.
7. The warp arm asks `PhaseOrigin` for `FieldWarpFetch`: the code fetch, with `withTransportCause`'s probe read only when it failed, then the upstream and the head.
   A failed fetch ends at stage `fetch`, and a failed upstream or head read at stage `resolve`.
   A head level with its upstream answers nothing more.
8. It asks `FieldWarpOwed`, the hub location and `primeAheadByOwedTips`' answer, whose failures end at stage `classify`; owed landings alone answer nothing more.
   It asks `FieldWarpDirty`, whose failure ends at stage `dirty-check`; a dirty warp ends with `ErrWarpDirty`.
   It asks `FieldWarpFastForward`, whose failure ends at stage `classify`.
9. A fast-forward lists `ActionResetHard` (`SHA` the upstream), whose runner calls `Fabric.ResetHard`, so `destroy.go`'s guards run at execution (D4), then `recordWarpAdvance` and `fireTookIn`, keeping the seam warning in the facts; a failed reset ends at stage `reset`.
10. Otherwise the rewrite is detected, and it asks `FieldWarpRewrite`: the tracking ref, its reflog (`trackingReflog`) and `classifyRewrite`'s kind and dropped commits.
    A rewound branch asks `FieldWarpPrime`, and one not the prime's asks `FieldWarpBranch` and ends with `ErrWarpRewound` and `rewoundWayForward`'s text.
    It asks `FieldWarpUnreached`: the local-only commits, read in order until the first that no reflog value reaches, as today's loop stops there; such a commit ends with `ErrWarpDivergedUnpushed`.
    Each of these reads' failures ends at stage `reflog`.
11. It lists `ActionIndexRebuild` (`RebuildIndex`), then asks `FieldWarpIndex`, the index's path and entries; both fail at stage `load-index`.
    An empty index lists `ActionResetHard`, and the flow is done once it ran.
    Otherwise it asks `FieldWarpAnchor`, `reachableAnchor`'s walk, whose failure ends at stage `anchor-walk`; no surviving anchor ends with `ErrNoSurvivingAnchor`.
12. It lists `ActionResetHard`, then `ActionReanchorCommit` (`SHA` the upstream), whose runner takes the weft write lock as today and commits the empty snapshot with the `Warp-SHA` trailer; its failure ends at stage `reanchor`.

`PullVerdict` returns the `PullOutcome`: the opening's answer, whether the weft pulled, the weft stop's kind with its paths, and the warp results, `WarpFetched`, `WarpAdvanced`, `NewWarpHEAD`, `RewriteDetected`, the anchor and reanchor SHAs and `Reconciled`, with the warp stop's error or stage.
`Fabric.runPull` drives the rule and returns the snapshot it ended on beside the result.
`Fabric.Pull` calls it, keeping its signature and doc comment, and builds today's `PullResult`, `*WeftStopError` with `weftDirtyStop`'s and `weftConflictStop`'s texts, `*PartialPullError` with its stage, and their join when both sides stopped.
It logs each warned-past weft failure and `logWeftReplay` as today.
`PullSnapshotForTest`, in `export_test.go`, returns what `runPull` returns.
`primeAheadByOwedTips` keeps its reads and returns its answer as the `FieldWarpOwed` read.
`ActionWeftPull` and `ActionResetHard` are general kinds: card 9's fast-forward lists them too, with runners of its own.

**Tests.**
`TestPullFlow` (tier0, parallel) walks `PullRule` through `checkFlow`, one row per step above:
the seams asked first and an unsupplied seam refused; `SkipGit` answering nothing; a merge record ending the flow;
each weft read asked in order, a failed probe and no upstream going on to warp, a move-record stop and an empty-marker stop each asking the branch and never the fetch, each anchor stop asking the branch and skipping warp, the weft pull listed, a failed pull asking the sides, the dirty read and the dirty stop, the ended candidates asked, the ended-set reads asked only with a slug found, the replay listed, and each replay outcome;
each warp read asked in order, a level head, owed landings, a dirty warp, the fast-forward reset, the rewound task branch and the rewound prime reading on, an unreached commit, the index rebuild and an empty index's reset, no surviving anchor, and the reset then the reanchor commit;
and `PullVerdict` for each stage name and each stop.
It adds about 0.1 seconds to a tier0 run.

`TestPull_WeftDivergedWarpAdvancesCleanly` is the flow's seam test (D6).
Its local-commit replay row runs through `PullSnapshotForTest` and asserts the phases read (`pre_lock` then `origin`, each recorded once, as `runRule` records a phase), the weft's ahead and behind commits and warp's fast-forward read on the real pair, and the weft pull, the replay and the reset run in that order.
It also asserts the pull's printed mutation entries as a literal list, written against today's code, so the move leaves them unchanged (D4, D5).

Every other tier1 pull test stays, since each pins what no core row can: `TestPull_AbortsOnUnpushedPlusDiverged`, `TestPull_NoSurvivingAnchorAborts`, `TestPull_DirtyWarpRefusesBeforeMovingWarp` and `TestPull_EmptyIndexNoDrift` alone pin that the refuse-diverged, refuse-no-anchor, refuse-dirty and reset-with-no-index steps map to `ErrWarpDivergedUnpushed`, `ErrNoSurvivingAnchor` and `ErrWarpDirty` with neither side moved, or to a reset, on a real pair (`ResetHard`'s guard in `destroy.go` returns a destructive refusal, not `ErrWarpDirty`);
the pause and lock interleaving tests pin the engine's locks (D6);
and the weft replay, conflict, dirty and anchor-stop subtests, the partial-error join, the anchored-dir read, the unreadable upstream, the namespace refusal and the reflog reads pin the engine's reads and stops.

D12: `internal/fabricengine/pull_integration_test.go` drops `internal/testkit/boardkit`.
Its `boardkit.InstallReplay` calls sit at `pull_integration_test.go:88` in `TestPull_AbortsOnUnpushedPlusDiverged`, at `:234` and `:327` in `TestPull_WeftDivergedAndWarpFetchFails_PartialError`, at `:692` in `TestPull_UpstreamAnchorStopRunsInTheAnchoredDir` and at `:794` in `TestPull_ReflogJudgesUnpushedAndRewinds`.
In each of those tests the weft commits are moved off the run record directories onto a records path no run owns, so `weftEndedByOrigin` finds no run and needs no run ledger, and the call goes.

`internal/fabriccore/doc.go` gains a paragraph: the pull's flow refuses an unsupplied process, brings the weft level by a pull or a replay under the replay's locks, and moves warp by a reset, refusing a dirty, rewound or unreachable warp and re-anchoring after a rewrite.

**ImpactSummary:** `Fabric.Pull` runs as one core flow with fields and action kinds of its own; its callers in `fabriccli`, `battencli` and the hub pull see no change, every tier1 pull test stays, one gains the flow's snapshot assertions, and the file drops its board kit.

**Commit:** 7: fabric: run the pull's weft and warp arms as one core flow
