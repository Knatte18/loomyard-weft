# Card 7 — pull-verdicts

**Create:**
- `plan:internal/fabriccore#PullOpening` -> `type PullOpening string`
- `plan:internal/fabriccore#JudgePullOpening` -> `func JudgePullOpening(skipGit, mergeRecord bool) PullOpening`
- `plan:internal/fabriccore#WeftPullFacts` -> `type WeftPullFacts struct`
- `plan:internal/fabriccore#WeftPullStep` -> `type WeftPullStep string`
- `plan:internal/fabriccore#WeftPullWarnPast` -> `const WeftPullWarnPast WeftPullStep = "warn_past"`
- `plan:internal/fabriccore#WeftPullDirtyStop` -> `const WeftPullDirtyStop WeftPullStep = "dirty_stop"`
- `plan:internal/fabriccore#WeftPullReplay` -> `const WeftPullReplay WeftPullStep = "replay"`
- `plan:internal/fabriccore#JudgeUnmovedWeft` -> `func JudgeUnmovedWeft(facts WeftPullFacts) WeftPullStep`
- `plan:internal/fabriccore#WarpPullFacts` -> `type WarpPullFacts struct`
- `plan:internal/fabriccore#WarpPullStep` -> `type WarpPullStep string`
- `plan:internal/fabriccore#WarpPullNext` -> `func WarpPullNext(facts WarpPullFacts) WarpPullStep`
- `plan:internal/fabriccore_test#TestPullVerdicts` -> `func TestPullVerdicts(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Fabric.Pull`
- `internal/fabricengine#Fabric.settleUnmovedWeft`
- `internal/fabricengine#Fabric.pullWarpArm`
- `internal/fabricengine#Fabric.refuseUnsafeRewrite`
- `internal/fabricengine#Fabric.reanchorAfterRewrite`
- `internal/fabricengine#primeAheadByOwedTips`
- `internal/fabricengine_test#TestPull_AbortsOnUnpushedPlusDiverged`
- `internal/fabricengine_test#TestPull_WeftDivergedAndWarpFetchFails_PartialError`
- `internal/fabricengine_test#TestPull_WeftDivergedWarpAdvancesCleanly`
- `internal/fabricengine_test#TestPull_UpstreamAnchorStopRunsInTheAnchoredDir`
- `internal/fabricengine_test#TestPull_ReflogJudgesUnpushedAndRewinds`

**Uses:**
- `internal/fabricengine/doc.go`

**Intent:** Move `Fabric.Pull`'s decisions into `internal/fabriccore`, as judges the engine asks after each read, the shape the merge checks take for a check over several git answers (D2, D3, D6).
`Fabric.Pull`'s reads, locks, guards, errors, `PartialPullError` stages and mutation entries are unchanged (D4, D5).

**Opening.** `JudgePullOpening` is `Fabric.Pull`'s first decision, made after card 5's seam refusal: `SkipGit` ends the pull with an empty result; a fabric merge record on the pair refuses, which the engine returns as today's `*ErrMergeInProgress`; otherwise the pull goes on.
`PullOpening` is a closed set of three string constants declared beside it.

**Weft arm.** `JudgeUnmovedWeft` is the decision of `settleUnmovedWeft` once the failed fast-forward has fetched origin's tip.
`WeftPullFacts` holds `Behind` and `Ahead` (the counts of commits each side lacks) and `Dirty` (the count of tracked uncommitted paths, read only when `Ahead` is zero).
Nothing behind is `WeftPullWarnPast`; nothing ahead with no dirty path is `WeftPullWarnPast`; nothing ahead with a dirty path is `WeftPullDirtyStop`; anything ahead is `WeftPullReplay`.
The engine keeps today's warn-past on an upstream that is no longer configured as a read guard before it asks: `settleUnmovedWeft` runs only once `pullWeftArm` found an upstream, so the judge takes no fact for a state its caller has ruled out.
The engine reads `Dirty` only after the core answers that `Ahead` is zero, as today, so it starts no more git processes.

**Warp arm.** `WarpPullNext` names the next step of `pullWarpArm`, `refuseUnsafeRewrite` and `reanchorAfterRewrite` from the facts read so far.
`WarpPullFacts` holds, each with a flag saying it was read: `Level` (local HEAD equals the fetched upstream), `OwedAhead` (the prime ahead only by owed landings, today's `primeAheadByOwedTips`), `Dirty`, `FastForward`, `Rewound` with `Prime`, `Unreached` (a local-only commit no reflog value reaches), `IndexEmpty` and `AnchorFound`.
`WarpPullStep` is a closed set of string constants declared beside it, one per answer: a read to make next (owed, dirty, fast-forward, rewrite, unreached, index, anchor) or a terminal step (level, refuse dirty, reset, refuse rewound, refuse diverged, reset with no index, refuse no anchor, reanchor).
Its order is today's: level ends; owed-ahead ends; dirty refuses with `ErrWarpDirty`; a fast-forward resets; a rewound task branch that is not the prime's refuses with `ErrWarpRewound`; an unreached local commit refuses with `ErrWarpDivergedUnpushed`; an empty index resets; no surviving anchor refuses with `ErrNoSurvivingAnchor`; else reset and reanchor.
The engine keeps every read behind its step (`classifyRewrite` and the reflog walk stay engine reads, since they are git answers), runs `ResetHard` and the reanchor commit as today, and keeps each `PartialPullError` stage name where today's code sets it.
`primeAheadByOwedTips` keeps its reads and returns its answer as the `OwedAhead` fact.

**Tests.**
`TestPullVerdicts` (tier0, parallel) has one row per branch of the three judges: each `PullOpening`; each `WeftPullStep` from its facts; and for `WarpPullNext` each read it asks in order and each terminal step, including the prime's rewound branch reading on past the rewind.
It adds about 0.05 seconds to a tier0 run.

Every tier1 pull test stays, since each pins what no core row can: `TestPull_AbortsOnUnpushedPlusDiverged`, `TestPull_NoSurvivingAnchorAborts`, `TestPull_DirtyWarpRefusesBeforeMovingWarp` and `TestPull_EmptyIndexNoDrift` alone pin that the refuse-diverged, refuse-no-anchor, refuse-dirty and reset-with-no-index steps map to `ErrWarpDivergedUnpushed`, `ErrNoSurvivingAnchor` and `ErrWarpDirty` with neither side moved, or to a reset, on a real pair (`ResetHard`'s guard in `destroy.go` returns a destructive refusal, not `ErrWarpDirty`);
the pause and lock interleaving tests pin the engine's locks (D6);
and the weft replay, conflict, dirty and anchor-stop subtests, the partial-error join, the anchored-dir read, the unreadable upstream, the namespace refusal and the reflog reads pin the engine's reads and stops.
`TestPull_WeftDivergedWarpAdvancesCleanly`'s local-commit replay row also asserts the pull's printed mutation entries as a literal list, written against today's code, so the move leaves them unchanged (D4, D5).

D12: `internal/fabricengine/pull_integration_test.go` drops `internal/testkit/boardkit`.
Its `boardkit.InstallReplay` calls sit at `pull_integration_test.go:88` in `TestPull_AbortsOnUnpushedPlusDiverged`, at `:234` and `:327` in `TestPull_WeftDivergedAndWarpFetchFails_PartialError`, at `:692` in `TestPull_UpstreamAnchorStopRunsInTheAnchoredDir` and at `:794` in `TestPull_ReflogJudgesUnpushedAndRewinds`.
In each of those tests the weft commits are moved off the run record directories onto a records path no run owns, so `weftEndedByOrigin` finds no run and needs no run ledger, and the call goes.

**ImpactSummary:** the pull asks three new core judges; `Fabric.Pull`'s callers in `fabriccli` and `battencli` see no change, every tier1 pull test stays, and the file drops its board kit.

**Commit:** 7: fabric: move the pull's weft and warp decisions into the core
