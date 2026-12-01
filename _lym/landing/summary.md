# fabric: cut pull, replay and hub-pull tests that repeat other pins

The commit that moved pull, replay and reconcile rules into `internal/fabriccore` (`07b2df8e6`) grew fabric's test code by a net 162 lines,
though the move was meant to shrink it.
This change deletes engine tests in `internal/fabricengine` whose remaining assertions are already held elsewhere:
by a `tier0` table in `internal/fabriccore`, or by another engine test that drives the same effect.
A test stays where it alone pins an engine read, an error mapping, a lock or an effect on a real repository.

Test files of the three fabric packages, measured with `git show --numstat`:

| | Added | Deleted | Net |
| --- | --- | --- | --- |
| `07b2df8e6` | 1879 | 1717 | +162 |
| This change | 43 | 236 | -193 |
| Both together | | | -31 |

Measured over that part's whole review range instead (+1928, -1604, net +324), the sum is +131, still positive.
The cut stops at -193 because every remaining test is the only pin of something.

## What is deleted, and what holds each rule now

- `TestPull_EmptyIndexNoDrift`: `TestPullFlow`'s `EmptyIndexResets` and `EmptyIndexDone` rows hold the reset with no re-anchor commit.
  On a real pair, the first subtest of `TestPull_ReflogJudgesUnpushedAndRewinds` still drives the index rebuild, reset and re-anchor.
- The origin marker-change subtest of `TestPull_WeftDivergedWarpAdvancesCleanly`:
  `TestPull_UpstreamAnchorStopRunsInTheAnchoredDir` drives the same stop and pins a longer way forward, the anchored directory included.
  `TestPullFlow`'s `AnchorStopSkipsWarp` and `UpstreamStopAsksTheBranch` rows hold that neither side moves.
- The all-empty replay subtest of `TestPull_ReflogJudgesUnpushedAndRewinds`:
  `TestRecordsReplay`'s first subtest drops an empty commit on a real weft.
- `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails` becomes the `Pull` row of `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs`.
  That table already asserts the same fixture, the refusal naming the refspec command and tracking refs left in place.
  `TestPullFlow`'s `NamespaceUnread` row and `Verdict_NamespaceFailure` row hold the rest: no action, and the error on the weft side.
- The record-kind loop of `TestFastForwardPair_MovesBehindPairToUpstream`: the seam row asserts the whole mutation record.
  The other rows still assert each side's HEAD.
- The second, up-to-date run of `TestPullHub_MovesEverySideOriginMoved`, so far named `TestPullHub_MovesEverySideOriginMovedThenReportsUpToDate`:
  `TestBoltAndHubPullFlows`'s `HubVerdict_` rows hold the up-to-date verdict.
  The engine's moved-or-current read is still driven on both outcomes, moved in that test and current for the prime in `TestPullHub_StopsABoardSideAndAPairSideWithTheirDetail`.
- The seed-restore row of the diverged case in `TestBolt_PullThenCommitWritten`:
  `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`'s conflicting-board-commit case drives the same replay over a dropped seed commit back to the original tip.
  The diverged case keeps the skip, the clean board, the empty record, the single log line and the way forward.
- The no-replayer cherry-pick subtest of `TestBoltReplayers`:
  `TestBoltPull_ReplaysAMovedBoardAsOneFlow` cherry-picks an unclaimed commit on a real board.
  `TestReplayFlow`'s `ABoltSeedCommitIsDropped` and `TestReplayClassification` hold the classification.

## Assertions the earlier part gave up, checked again

The change description of `07b2df8e6` listed engine and real-hub assertions given up with its deleted tests.
Each one now:

- A records replay's `Conflicts` list:
  the both-sides subtest of `TestPull_WeftDivergedWarpAdvancesCleanly` asserts the way forward built from exactly `status.json`.
  `TestReplayFlow`'s `Verdict_ConflictedPick` and `TestPullFlow`'s `Verdict_Conflict` hold the list.
- A non-seed commit of a stencil file: `TestReplayClassification`'s `IsSeedCommit_` rows classify it as no seed commit.
  The pick itself is path-blind and stays driven by `TestRecordsReplay` and `TestBoltPull_ReplaysAMovedBoardAsOneFlow`.
- The `Dropped` list after a lone conflicting seed commit: `TestReplayFlow`'s `Verdict_DoneBoltReplayWithASeedAndAByEntryCommit` holds it.
  On a real board, `TestBolt_PullThenCommitWritten`'s seed-drop case asserts the seed gone, upstream under HEAD and the board one commit past it.
- `ErrReplayConflict` on a Bolt replay: `TestOutcomeClassOf` maps the error to its class,
  and `TestBoltAndHubPullFlows`'s `Verdict_ConflictedReplay` maps the class to the diverged skip.
- Given up still, with no guard at any tier:
  - a healthy pair keeping the root `.scratch` link and its exclude line, with no `link_removed` entry and no refused stale removal logged;
  - reconcile on an unbound hub writing no binding file.
    `TestReconcileVerdicts`' `BindingNoRecord` row holds the verdict, and the reconcile code has no binding write.

## Coverage given up by this change

- No engine test reads an empty correspondence index on a real pair.
- No engine test asserts that a weft which did not move has no advance entry in the fast-forward's record.
- No test asserts that a second hub pull right after the first records no mutation.
- No engine test replays with an empty replayer registry and a commit no replayer claims.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
