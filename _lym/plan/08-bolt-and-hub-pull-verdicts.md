# Card 8 — bolt-and-hub-pull-verdicts

**Create:**
- `plan:internal/fabriccore#BoltPullFacts` -> `type BoltPullFacts struct`
- `plan:internal/fabriccore#BoltPullStep` -> `type BoltPullStep string`
- `plan:internal/fabriccore#BoltPullNext` -> `func BoltPullNext(facts BoltPullFacts) (BoltPullStep, fabriclayout.BoltSkip)`
- `plan:internal/fabriccore#BoltFetchFailedDetail` -> `func BoltFetchFailedDetail(remote, path, cause string) string`
- `plan:internal/fabriccore#BoltDirtyDetail` -> `func BoltDirtyDetail(path, cause string) string`
- `plan:internal/fabriccore#HubPairSideBeforePull` -> `func HubPairSideBeforePull(skipGit, beam, hasUpstream bool) (outcome fabriclayout.HubPullOutcome, detail string, pull bool)`
- `plan:internal/fabriccore#HubPairSideAfterPull` -> `func HubPairSideAfterPull(weftPulled, moved bool, seamWarning string) (fabriclayout.HubPullOutcome, string)`
- `plan:internal/fabriccore#HubSideMoved` -> `func HubSideMoved(moved bool) fabriclayout.HubPullOutcome`
- `plan:internal/fabriccore_test#TestBoltAndHubPullVerdicts` -> `func TestBoltAndHubPullVerdicts(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Bolt.pullFetched`
- `internal/fabricengine#Bolt.dirtyDetail`
- `internal/fabricengine#pullBoardSide`
- `internal/fabricengine#pullPairSide`
- `internal/fabricengine#movedOrCurrent`
- `internal/fabricengine_test#TestBolt_PullThenCommitWritten`
- `internal/fabricengine_test#TestBolt_PushRecordedRetryHeldByAPauseWithoutTheBoardLocks`
- `internal/fabricengine_test#TestBolt_PushRecordedRetryHoldsTheBoardWriteLockForTheReplayAlone`
- `internal/fabricengine_test#TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`
- `internal/fabricengine_test#TestPullHub_MovesEverySideOriginMovedThenReportsUpToDate`
- `internal/fabricengine_test#TestWorktreeSeam_Events`

**Delete:**
- `internal/fabricengine_test#TestPullHub_HonorsSkipGitWithEverySideUpToDate`

**Uses:**
- `internal/fabricengine#InstallWorktreeSeam`
- `internal/fabricengine/doc.go`

**Intent:** Move the Bolt pull's and the hub pull's decisions into `internal/fabriccore` (D6, Delivers "bolt", "hubpull").
Every lock, read, skip, log line and mutation entry stays as today (D4, D5).

**Bolt pull.** `BoltPullNext` is `pullFetched`'s decision after each read.
`BoltPullFacts` holds `FetchFailed`, `HasUpstream`, `Behind` and `Ahead` (commit counts), and, once a replay ran, `ReplayDirty` and `ReplayDiverged` (a replay conflict or a destructive refusal).
Its answers, in today's order: a failed fetch with no upstream does nothing; a failed fetch skips as `fetch_failed`; no upstream or nothing behind does nothing; nothing ahead fast-forwards; otherwise replay; a dirty replay skips as `dirty`; a diverged replay skips as `diverged`.
A failed fast-forward stays the engine's `dirty` skip, as today.
`BoltFetchFailedDetail` and `BoltDirtyDetail` word today's two details, byte for byte (`fetching <remote> for the board at <path> failed (<cause>); re-run the command once the remote is reachable`, and `dirtyDetail`'s text);
`Bolt.dirtyDetail` returns `BoltDirtyDetail`'s text, and the diverged detail stays in the engine beside `recordsConflictWayForward`, which it calls.
`BoltPullStep` is a closed set of string constants declared beside it, one per answer.

**Hub pull.** `pullPairSide` asks the core twice, at the points today's code decides.
`HubPairSideBeforePull` is asked before `Open` and before `lockPair` takes the parent lock, with `hasUpstream` read only for a beam, as today: skipped git is up to date with `git is skipped, so nothing was pulled`; a beam with no upstream is up to date with `the code branch has no upstream to pull from`; otherwise `pull` is true and the engine opens, locks and pulls.
So no lock is taken and no pull runs where today's code takes and runs none (D2, D4).
`HubPairSideAfterPull` is asked once the pull returned without an error: a weft not pulled stops with today's re-run detail; otherwise moved or up to date; a seam warning is appended to the detail with `; ` as today.
A pull that failed keeps its error text, joined with the seam warning, in the engine.
`pullBoardSide` and `movedOrCurrent` ask `HubSideMoved`, moved when the record grew, so the board side, which has no records arm, reads no weft fact.

**Tests.**
`TestBoltAndHubPullVerdicts` (tier0, parallel) has one row per answer of each function and one per detail wording, the exact texts taken from today's literals.
It adds about 0.05 seconds to a tier0 run.

Deleted: `TestPullHub_HonorsSkipGitWithEverySideUpToDate`, whose one assertion, every side up to date under skipped git with nothing run, is the skipped-git row of `HubPairSideBeforePull` and `Bolt.Pull`'s unchanged `SkipGit` return; `TestBolt_PullThenCommitWritten` drops its fetch-failure subtest, whose skip and detail are the `fetch_failed` rows.
Kept: `TestPullHub_MovesEverySideOriginMovedThenReportsUpToDate`, the one flow test of the hub pull, which also asserts the first `PullHub`'s printed mutation entries as a literal list written against today's code (D4, D5);
the stopped-side and unreadable-beam tests, which pin that one side's stop leaves the others pulled;
and `TestPullHub_StopsABoardSideAndAPairSideWithTheirDetail`, which alone reaches, on a real hub, a records origin that cannot be reached leaving `PullResult.WeftPulled` false and the pair side stopped.

D12: `internal/fabricengine/boltpullfirst_integration_test.go` drops `internal/testkit/boardkit`.
Its `boardkit.InstallReplay` calls sit in the four `TestBolt_` tests this card edits;
in each, the board commits are moved onto board paths no registered replayer claims, so the replay picks them by cherry-pick and needs no board replayer, and the call goes.
A subtest whose assertion is the board replayer's by-entry merge moves instead as a row of card 6's `TestBoltReplayByEntry`.

D12: `TestWorktreeSeam_Events` drives `Fabric.Pull`, `Bolt.Pull`, `PullHub` and `FastForwardPair` and observes the worktree seam's made and took-in events through `internal/heddleengine` and `boardkit`.
It uses heddle only to observe fabric, so it is rewritten over fabric's own seam: it installs, through `fabricengine.InstallWorktreeSeam`, a recording implementation of fabric's `WorktreeSeam` interface of its own, and asserts the events each verb fires, the same events and order it asserts today.
It installs a process-global seam, so it puts the one before back when it ends and calls no `t.Parallel`, as D13's sequential rule asks.
`internal/fabricengine/worktreeseam_integration_test.go` drops its `internal/heddleengine` and `internal/testkit/boardkit` imports.

**ImpactSummary:** the Bolt pull and the hub pull ask five new core functions and two wording functions; their callers across `beamcli`, `machinecli`, `adoptcli`, `battencli`, `boardengine`, `hubreconcile` and `fabriccli` see no change, one tier1 test goes, and the worktree seam test leaves heddle.

**Commit:** 8: fabric: move the Bolt pull's and the hub pull's decisions into the core
