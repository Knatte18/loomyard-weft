# fabric: move pull, replay and reconcile rules into fabriccore

The rules of pull, hub pull, records and Bolt replay, Bolt pull, reconcile, parent tips, fast-forward,
the code-tip settle, the ended-run set and the upstream-run verdict now live in `internal/fabriccore`,
as pure flows over a snapshot that return an action list.
`internal/fabricengine` keeps the reads, the locks, the guarded effects and the tags.
This lets those rules be tested over made-up snapshots without building repositories.
No verb is meant to refuse, print, write or push anything different.

`internal/fabricengine` also stops depending on two modules above it for this code:

- Run paths and run status records now reach fabric through the required seams.
  `internal/fabriccli`'s installer fills the new fields from `internal/shedrun` and `internal/shedengine`.
- `StencilSource` and `StencilBaseByStamp` move to the new `internal/stencilsource`,
  over four path-taking reads fabric adds: `CommitExistsAt`, `IsAncestorAt`, `PathRevisions` and `FileAtRevision`.
  `internal/stencilcli` and `cmd/lym`'s stencil seeding import it.

Separately, the Landlock `resolve-unix` probe now creates its socket directory under the process run directory,
not in the bare system temp directory.

## Design decisions

- The code-tip settle hands the status codec the previous transition's status bytes with the status and lock paths.
  The adapter writes them through `state.WriteJSON` with shed's status type,
  because which unknown keys survive depends on the written Go type, which bytes do not carry.
- A process lacking a required seam is refused before anything moves: `Fabric.Pull` without the run-records paths,
  and the code-tip settle, upstream-run check and replay's Finalize check without what they read.
  The `lym` binary installs every seam.
- A rule's refusal is its own outcome class, refused, so a refused push retry ends the push through it.
- `internal/shedengine` tests spell the code-tip trailer as `hubforge.CodeTipTrailerKey`,
  since a package outside fabric's owner set may not carry the `fabriclayout` constant.

## Tests

Fabric's own test code was meant to shrink and instead grows by a net 162 lines:

| Package | Added | Deleted | Net |
| --- | --- | --- | --- |
| `internal/fabricengine` | 496 | 1717 | -1221 |
| `internal/fabriccore` | 1315 | 0 | +1315 |
| `internal/fabriccli` | 68 | 0 | +68 |

New `fabriccore` tables hold each flow's refusals, verdicts, phase requests and action order:
`TestPullFlow`, `TestReplayClassification`, `TestReplayFlow`, `TestBoltAndHubPullFlows`, `TestReconcileVerdicts`,
`TestReconcileSweepFlow`, `TestFastForwardAndParentTips`, `TestCodeTipSettle`, `TestEndedRuns`,
`TestFinalizeEntered` and `TestHeadAnswerKept`.

### Deleted, with what holds the rule now

- `TestRecordsReplay`, records side:
  - conflict and dirty-path cases: the matching subtests of `TestPull_WeftDivergedWarpAdvancesCleanly`.
- `TestRecordsReplay`, Bolt side:
  - stencil cherry-pick: `TestBoltReplayers`, `TestBolt_PullThenCommitWritten` and `TestReplayClassification`.
  - conflicting seed commit dropped: `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`.
  - conflicting non-board commit: the diverged subtest of `TestBolt_PullThenCommitWritten`.
- `TestRecordsReplay`, ended set:
  - done on origin's tip, local-only entry and reused slug: `TestEndedRuns`.
  - the records-side half of the ended-entry case: the set-aside case still in `TestRecordsReplay`.
- `TestBolt_PullThenCommitWritten`:
  - seed message on a path outside the subtrees: `TestReplayClassification`.
  - fetch failure: the no-upstream failed-fetch case and `TestBoltAndHubPullFlows`.
  - no upstream with a working fetch: the failed-fetch case and `TestBoltAndHubPullFlows`.
  - the separate one-write fast-forward: the two-write case.
- `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`, no seed commits ahead:
  the same test's conflicting-board-commit case.
- `TestPullHub_HonorsSkipGitWithEverySideUpToDate`: `TestBoltAndHubPullFlows`.
- `TestReconcile_UnboundHubIsReportedNotBackfilled`, `TestReconcile_NoWarpOriginIsSkipped`
  and `TestReconcile_CorrectJunctionsAreNoOp`: rows of `TestReconcileVerdicts` hold the verdicts and detail strings alone;
  what the first and last asserted on a real hub is given up (see "To check by hand").
- `TestReadParentTips`, equal and ahead rows: `TestFastForwardAndParentTips`.
- `TestReturnToPreviousTransition`, one-transition case: `TestCodeTipSettle`.
- `TestSeedCommitSignature`: subject and recognizer rows are in `TestReplayClassification`;
  its label rows are dropped with no successor.

### Moved, with the rule each guards

- To `boardengine`'s `TestBoltReplayByEntry`:
  - from the Bolt replay cases: merge by entry with the README re-rendered, project files beside the board,
    origin winning a field with the local commit tagged, the run lock's refusal,
    one commit applied by two replayers, an ended entry's change set aside with the rest kept,
    and a failed or refused restore after a failed apply;
  - a ledger loss naming no entry is tagged under the ledger's name;
  - a write runs after both sides' entries merge;
  - a rejected board push lands on origin in a one-repository hub.
- To `boardengine`'s `TestEndedSetOnOrigin`: origin's ref is read, not the local tip, and the ledger's history is walked.
- To `heddleengine`'s `TestBoltReplayOfHeddleEntries`: heddle entries merge by entry,
  and a field changed on both sides keeps origin's value.
- To `heddleengine`'s `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam`: a clone renders the prime.
- To `shedengine`'s `TestReplayFinalizeCheck`: which run statuses count as past the Finalize merge.
- To `shedengine`'s `TestReturnToPreviousTransition`: the commit holds the previous status and tip,
  and a returned tip is not pushed on hand-over.
- To `shedengine`'s `TestUpstreamRunUnfinished`: the verdict reads origin's fetched tip.
- To `stencilsource`: `TestStencilSource_BuildAncestryFollowsTheRevision` (source shapes, build ancestry, writer order)
  and `TestStencilBaseByStamp` (lookup by stamp, now also past a revision that deleted the stencil).

New in `shedengine`: the status file's bytes after a code-tip settle, unknown key included;
a second return that commits nothing says so; and `TestReplayRefusesAnUnsuppliedCodec`.

### Kept or added in fabric, with the rule each alone guards

- `TestRecordsReplay`: pick and empty drop; a tag on another commit stops before the branch moves;
  a non-dirty reset failure; set-aside under tags with the flow's phases and actions.
- `TestBoltReplayers`: no replayer, no run ledger, the ended-set and owner reads refusing,
  and the by-entry flow's phases, claimants, baseline and actions.
- `TestPull_WeftDivergedWarpAdvancesCleanly`: the pull's phases, facts, actions, mutation entries and error mappings.
- `TestPull_AbortsOnUnpushedPlusDiverged`, `TestPull_NoSurvivingAnchorAborts`,
  `TestPull_DirtyWarpRefusesBeforeMovingWarp`, `TestPull_EmptyIndexNoDrift`: each refusal or reset on a real pair.
- `TestPull_WeftDivergedAndWarpFetchFails_PartialError`, `TestPull_UpstreamAnchorStopRunsInTheAnchoredDir`,
  `TestPull_WeftUpstreamUnreadableIsAnError`, `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails`,
  `TestPull_ReflogJudgesUnpushedAndRewinds`: the joined error, anchored directory, unreadable upstream,
  namespace refusal and reflog reads.
- `TestPull_ReplayHeldByAPauseWithoutTheWeftLocks`, `TestPull_ReplayWaitsOnOneWeftLockWithoutTheOther`: replay locking.
- `TestBoltPull_ReplaysAMovedBoardAsOneFlow`: the Bolt pull's phases, reads, replay and mutations.
- `TestBolt_PullThenCommitWritten`: each write landing after the pull, the seed drop, the diverged and dirty skips,
  which paths are committed and recorded, a board with no upstream, and the order against the push and write locks.
- `TestBolt_PullThenCommitWritten_RefusesARecordsStoreWithNoNamespacedFetchRefspec`:
  the refusal names the restoring command and no write runs.
- `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`: a rejected push drops a conflicting seed commit,
  restores the tip on a conflicting board commit, and keeps the drop when the retry fails.
- `TestBolt_PullHeldByAPauseWithoutTheBoardWriteLock`: a paused pull holds no board write lock.
- `TestBolt_PushRecordedRetryHeldByAPauseWithoutTheBoardLocks`: a paused push retry holds neither board lock.
- `TestBolt_PushRecordedRetryHoldsTheBoardWriteLockForTheReplayAlone`: the retry's fetch, lock wait and push
  run with the board write lock free.
- `TestBoltReplay_NamesNoBoardFile`: the replay, ended-set and owner-read code names no board file.
- `TestOneRepositorySecondMachine_AdoptPullAndReplay`: a second machine's lifecycle in a one-repository hub.
- `TestOutcomeClassOf`: the error-to-class mapping, a refusal ahead of the other classes.
- `TestPullHub_*`: reads, pull order and mutations, and one side's stop leaving the others pulled.
- `TestReadParentTips`: each engine read is wired.
- `TestFastForwardPair_*`: the move's effects, a records side with no upstream,
  and each refusal leaving the pair unmoved with a nil error.
- `TestHeadContains*`: no history walk while a kept answer holds, and a new walk once it does not.
- `TestRunRecordVerbs_RefuseAnUnsuppliedSeam`: refusal before any fetch or move.
- `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs`: the namespace refusal before the fetch.
- `TestReconcile_*`: repair order and mutations; origin and record reads; a refused removal; a missing records repository;
  reserved names, user symlinks, empty anchor markers, markerless branches, vanished pairs and the scratch link.
- `TestUnwire_LeavesWarpBindingInPlace`: unwire keeps the binding record.
- `TestInstallRequiredSeams`: the installed adapters against real status records.

## To check by hand

- Fabric's test code grows instead of shrinking (net +162 lines over `internal/fabricengine`, `internal/fabriccore`
  and `internal/fabriccli`, table above).
  Decide whether to accept that or cut engine tests that are the only pin of a read or an error mapping.
  The engine's reconcile test files have not been checked whole for duplicates.
- Coverage given up in `internal/fabricengine` by the replay cases deleted above:
  - no engine test asserts that a records replay's `Conflicts` list equals the conflicting path,
    only that the way forward names it;
  - no engine test replays a non-seed commit of a stencil file;
    check that the remaining cherry-pick tests are enough;
  - no engine test asserts the `Dropped` list or HEAD at upstream after dropping a lone conflicting seed commit;
  - no engine test asserts `ErrReplayConflict` or `Conflicts` on a Bolt replay,
    only the diverged skip and its way forward.
- Coverage given up with two deleted reconcile tests; no test now asserts these on a real hub:
  - a healthy pair keeps the root `.scratch` link and its exclude line, records no `link_removed` there
    and logs no refused stale removal;
  - reconcile on an unbound hub writes no binding file, and no pair result carries a binding detail.
- The moved `TestBoltReplayByEntry` cases assert tags, board files and logs in place of the replay outcome's lists,
  since the public pull returns no outcome.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
