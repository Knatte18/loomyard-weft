# Card 8 — bolt-and-hub-pull-verdicts

**Create:**
- `plan:internal/fabriccore#BoltPullFacts` -> `type BoltPullFacts struct`
- `plan:internal/fabriccore#BoltPullOutcome` -> `type BoltPullOutcome struct`
- `plan:internal/fabriccore#FieldBoltNamespace` -> `const FieldBoltNamespace Field = "bolt_namespace"`
- `plan:internal/fabriccore#FieldBoltFetch` -> `const FieldBoltFetch Field = "bolt_fetch"`
- `plan:internal/fabriccore#FieldBoltUpstream` -> `const FieldBoltUpstream Field = "bolt_upstream"`
- `plan:internal/fabriccore#FieldBoltSides` -> `const FieldBoltSides Field = "bolt_sides"`
- `plan:internal/fabriccore#FieldBoltEnded` -> `const FieldBoltEnded Field = "bolt_ended"`
- `plan:internal/fabriccore#FieldBoltHub` -> `const FieldBoltHub Field = "bolt_hub"`
- `plan:internal/fabriccore#FieldBoltBranch` -> `const FieldBoltBranch Field = "bolt_branch"`
- `plan:internal/fabriccore#BoltPullRule` -> `func BoltPullRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#BoltPullVerdict` -> `func BoltPullVerdict(snapshot Snapshot) BoltPullOutcome`
- `plan:internal/fabriccore#BoltFetchFailedDetail` -> `func BoltFetchFailedDetail(remote, path, cause string) string`
- `plan:internal/fabriccore#BoltDirtyDetail` -> `func BoltDirtyDetail(path, cause string) string`
- `plan:internal/fabriccore#HubPullFacts` -> `type HubPullFacts struct`
- `plan:internal/fabriccore#FieldHubBeams` -> `const FieldHubBeams Field = "hub_beams"`
- `plan:internal/fabriccore#FieldHubBeamUpstream` -> `const FieldHubBeamUpstream Field = "hub_beam_upstream"`
- `plan:internal/fabriccore#ActionBoardPull` -> `const ActionBoardPull ActionKind = "board_pull"`
- `plan:internal/fabriccore#ActionPairPull` -> `const ActionPairPull ActionKind = "pair_pull"`
- `plan:internal/fabriccore#HubPullRule` -> `func HubPullRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#HubPullVerdict` -> `func HubPullVerdict(snapshot Snapshot) []fabriclayout.HubPullSide`
- `plan:internal/fabriccore_test#TestBoltAndHubPullFlows` -> `func TestBoltAndHubPullFlows(t *testing.T)`
- `plan:internal/fabricengine#Bolt.runPull` -> `func (b *Bolt) runPull(rec *Mutations, fetchErr error) (fabriccore.Snapshot, *lock.FileLock, fabriclayout.BoltSkip, string, error)`
- `plan:internal/fabricengine#BoltPullSnapshotForTest` -> `func BoltPullSnapshotForTest(b *Bolt, opts SyncOptions, rec *Mutations) (fabriccore.Snapshot, fabriclayout.BoltSkip, string, error)`
- `plan:internal/fabricengine#PullHubSnapshotForTest` -> `func PullHubSnapshotForTest(prime *lymcwd.Location, opts SyncOptions, lockPair PairLock) (fabriccore.Snapshot, fabriclayout.HubPullResult, error)`
- `plan:internal/fabricengine_test#TestBoltPull_ReplaysAMovedBoardAsOneFlow` -> `func TestBoltPull_ReplaysAMovedBoardAsOneFlow(t *testing.T)`
- `plan:internal/heddleengine_test#TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam` -> `func TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam(t *testing.T)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Bolt.Pull`
- `internal/fabricengine#Bolt.pullLocked`
- `internal/fabricengine#Bolt.dirtyDetail`
- `internal/fabricengine#PullHub`
- `internal/fabricengine#pullBoardSide`
- `internal/fabricengine#pullPairSide`
- `internal/fabricengine#movedOrCurrent`
- `internal/fabricengine_test#TestBolt_PullThenCommitWritten`
- `internal/fabricengine_test#TestBolt_PushRecordedRetryHeldByAPauseWithoutTheBoardLocks`
- `internal/fabricengine_test#TestBolt_PushRecordedRetryHoldsTheBoardWriteLockForTheReplayAlone`
- `internal/fabricengine_test#TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`
- `internal/fabricengine_test#TestPullHub_MovesEverySideOriginMovedThenReportsUpToDate`
- `internal/fabricengine_test#TestWorktreeSeam_Events`
- `plan:internal/boardengine_test#TestBoltReplayByEntry`

**Delete:**
- `internal/fabricengine#Bolt.pullFetched`
- `internal/fabricengine_test#TestPullHub_HonorsSkipGitWithEverySideUpToDate`

**Uses:**
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabriccore#ActionUpstreamFastForward`
- `plan:internal/fabriccore#ActionRecordsReplay`
- `internal/fabricengine#replayBolt`
- `internal/fabricengine#localLedgerRuns`
- `internal/fabricengine#hubLocationOfBolt`
- `plan:internal/fabriccore#EndedSetNext`
- `plan:internal/fabriccore#FieldEndedTip`
- `plan:internal/fabriccore#FieldEndedHistory`
- `internal/fabricengine#acquirePushAndWriteLocks`
- `internal/fabricengine/doc.go`

**Intent:** Run the Bolt pull and the hub pull as core flows through `runRule` (D2, D3, D6, Delivers "bolt", "hubpull", the parent's added entry "Plan keeps D2 and D3 rule shape for every verb").
Every lock, read, skip, log line and mutation entry stays as today (D4, D5).

**Bolt pull.** `Bolt.Pull` keeps its `SkipGit` return and its pause-gate admission before the fetch, as today.
`BoltPullFacts`, the snapshot's new `BoltPull` field, holds the fetch's failure, handed in, and with a flag per read: the namespace, the upstream with `HasUpstream` and its read error, the head, the commits each side lacks, the runs the local commits change with their created stamps, the hub location, and the branch.
`BoltPullRule`:

1. With no phase read, it asks `PhasePreLock` for `FieldBoltNamespace`, `originNamespaceAt`, whose error is returned with nothing fetched, as `fetchForPull` does.
2. It asks `PhaseOrigin` for `FieldBoltFetch`, the fetch, which holds no lock and keeps its failure for the next answer, as today.
3. It asks `PhaseUnderLock` for `FieldBoltUpstream`, the upstream alone, whose lock takes the board checkout's push lock and the board write lock through `acquirePushAndWriteLocks`, never waiting on either while it holds the other, as `pullLocked` does.
4. After a failed fetch, no upstream answers nothing, and any other answer, a read error included, skips as `fetch_failed`, with nothing more read, as `pullFetched` judges the fetch first today.
   After a fetch, an upstream read error is returned and no upstream answers nothing;
   otherwise it asks `FieldBoltSides`, the head and the commits each side lacks, whose read error is returned as today.
   Nothing behind answers nothing.
5. Nothing ahead lists `ActionUpstreamFastForward` (`Path` the board), whose runner is `MergeFFOnly` onto the upstream and records `KindRepoAdvanced`; a failed fast-forward skips as `dirty`, as today.
6. Otherwise it asks `FieldBoltEnded`, `localLedgerRuns`' runs the local commits ahead change and their created stamps, whose error is returned as today.
   With a run found, it asks `FieldEndedTip` and `FieldEndedHistory` as card 5's `EndedSetNext` names them, over origin's Bolt tip, until it answers done;
   with a run ended, it asks `FieldBoltHub`, `hubLocationOfBolt`, whose failure is logged with today's text and leaves the ended set empty, as `Bolt.endedByOrigin` does.
   It then lists `ActionRecordsReplay` (`Store` the Bolt store, `Path` the board, `Ref` the upstream), whose runner is `replayBolt`, card 6's flow.
   A done replay answers nothing more and the engine logs it through `logReplay`.
   `OutcomeReplayDirty` skips as `dirty`.
   `OutcomeReplayConflict` and `OutcomeDestructiveRefusal` ask `FieldBoltBranch` and skip as `diverged`.
   A replay that failed any other way, `ErrReplayerMissing` and card 5's seam refusal from the replay included, ends the flow with its error, which the engine returns as today (`bolt.go`'s default case).
   The rule asks no field for that state, and the verdict reads it from the replay's outcome alone.

`BoltPullVerdict` returns the skip and which detail it takes.
`BoltFetchFailedDetail` and `BoltDirtyDetail` word today's two details, byte for byte (`fetching <remote> for the board at <path> failed (<cause>); re-run the command once the remote is reachable`, and `dirtyDetail`'s text);
`Bolt.dirtyDetail` returns `BoltDirtyDetail`'s text, and the diverged detail stays in the engine beside `recordsConflictWayForward`, which it calls with the branch the flow read.
`Bolt.runPull` drives the rule with the fetch's failure handed in.
Its lock function's release, which `runRule` calls when the flow returns, releases the push lock alone and hands the held board write lock back, so `pullLocked` keeps today's contract:
`Bolt.Pull` releases the write lock at once, and `PullThenCommitWritten` lands its writes under it.
`pullFetched` goes, its reads now the flow's fields and its effects runners.
`BoltPullSnapshotForTest`, in `export_test.go`, runs `Bolt.Pull`'s flow and returns the snapshot beside its result.

**Hub pull.** `HubPullFacts`, the snapshot's new `HubPull` field, holds `SkipGit` and the board's path, handed in, the local beam candidates, each beam's upstream answer, and each side's pull result as its runner kept it.
`HubPullRule`:

1. With no phase read, it lists `ActionBoardPull` (`Path` the board), whose runner calls `Bolt.Pull` and keeps the skip, the detail, the error and whether the record grew.
2. It then lists `ActionPairPull` (`Path` the prime), skipped under `SkipGit`, which is up to date with `git is skipped, so nothing was pulled`.
   Its runner opens the pair and takes the parent lock through `lockPair`, holds it for that one pair's `Fabric.Pull` alone and releases it, as `pullPairSide` does today (D4), keeping the result, the error and the seam warning;
   a failed open or lock keeps its error.
   A failed action ends its list, as every failed action does (D3); the rule then lists the next side, so a side that stops never keeps the next one from running.
3. It asks `PhasePreLock` for `FieldHubBeams`, `localBeamCandidates`, whose error the engine returns with the sides already pulled, as today.
4. For each beam in worktree list order: a beam whose origin record could not be read is stopped with its error, and with no action;
   under `SkipGit` it is up to date as above;
   otherwise it asks `FieldHubBeamUpstream`, the beam's upstream probe, before any open or lock, as today: a failed probe is stopped, no upstream is up to date with `the code branch has no upstream to pull from`, and otherwise it lists `ActionPairPull`.

`HubPullVerdict` returns the sides in order.
A pull that failed is stopped with its error text; a weft not pulled is stopped with today's re-run detail; otherwise a side is moved when its record grew and up to date when it did not;
a seam warning is appended to the detail with `; ` as today.
So no lock is taken and no pull runs where today's code takes and runs none (D2, D4).
`PullHub` keeps its signature and doc comment and builds its result from the verdict; `pullBoardSide`, `pullPairSide` and `movedOrCurrent` become the runners and the moved-or-current read.
`PullHubSnapshotForTest`, in `export_test.go`, returns the snapshot beside `PullHub`'s result.

**Tests.**
`TestBoltAndHubPullFlows` (tier0, parallel) walks both rules through `checkFlow`.
`BoltPullRule`'s rows: the namespace asked first, then the fetch, then the upstream under the lock; a failed fetch with no upstream, with one and with an upstream read error, each asking nothing more; the sides asked after a fetch; no upstream and nothing behind; the fast-forward listed and its failure skipping dirty;
the ended candidates asked, the ended-set reads asked only with a run found, the hub asked only with a run ended, and the replay listed;
a dirty replay, a conflicted one and a refused one asking the branch, and a replay failed any other way ending with its error and no skip.
`HubPullRule`'s rows: the board pull listed first; the prime pull listed next, and skipped under `SkipGit`; a failed board pull still listing the prime; the beams asked next; a beam with an unreadable record stopped with no action; the beam's upstream asked before its pull; no upstream up to date.
Each verdict's answer has a row, and each detail wording one, the exact texts taken from today's literals.
It adds about 0.1 seconds to a tier0 run.

The flows' seam tests, one per flow shape (D6):
- `TestBoltPull_ReplaysAMovedBoardAsOneFlow` (tier1, parallel) is the Bolt pull's.
  On a board whose local commit sits on a path no replayer claims over a moved upstream, it runs through `BoltPullSnapshotForTest` and asserts the phases read (`pre_lock`, `origin`, `under_lock`), the commits each side lacks, and the replay run, beside the board's end state.
  It also asserts the `Mutations` the pull recorded as a literal list written against today's code.
- `TestPullHub_MovesEverySideOriginMovedThenReportsUpToDate`, the one flow test of the hub pull, runs its first pull through `PullHubSnapshotForTest`.
  It asserts the beams read and each side's pull run in order, beside its sides, and it keeps asserting the first `PullHub`'s printed mutation entries as a literal list written against today's code (D4, D5).

Deleted: `TestPullHub_HonorsSkipGitWithEverySideUpToDate`, whose one assertion, every side up to date under skipped git with nothing run, is the skipped-git row of `HubPullRule` and `Bolt.Pull`'s unchanged `SkipGit` return; `TestBolt_PullThenCommitWritten` drops its fetch-failure subtest, whose skip and detail are the `fetch_failed` rows.
Kept: the stopped-side and unreadable-beam tests, which pin that one side's stop leaves the others pulled;
and `TestPullHub_StopsABoardSideAndAPairSideWithTheirDetail`, which alone reaches, on a real hub, a records origin that cannot be reached leaving `PullResult.WeftPulled` false and the pair side stopped.
`TestBolt_PullThenCommitWritten`'s row `a commit of an unrelated path over a moved upstream replays and the write runs` passes its own recorder and asserts the result's `Mutations` as a literal list written against today's code, the replay's entries and the write's commit among them.

D12: `internal/fabricengine/boltpullfirst_integration_test.go` drops `internal/testkit/boardkit`.
Its `boardkit.InstallReplay` calls sit in the four `TestBolt_` tests this card edits;
in each, the board commits are moved onto board paths no registered replayer claims, so the replay picks them by cherry-pick and needs no board replayer, and the call goes.
A subtest whose assertion is the board replayer's by-entry merge moves instead as a row of card 6's `TestBoltReplayByEntry`:
`a board commit of an unrelated entry over a moved upstream replays and the write runs` (`boltpullfirst_integration_test.go:448`).
Its setup today rests on `newBoltFixture`, `moveUpstream` and `writeOf`, which `internal/boardengine`'s external tests cannot reach, so the row builds its board and moves the upstream from a second checkout through `internal/hubforge` and `boardkit`, as card 6's other moved rows do.
It drives `PullThenCommitWritten` with one write of its own and asserts the same board titles, one write run and no skip.
After it moves, `pushclasses_integration_test.go` is the one fabric caller of card 6's kept board helpers.

D12: `TestWorktreeSeam_Events` drives `Fabric.Pull`, `Bolt.Pull`, `PullHub` and `FastForwardPair` and records the worktree seam's made and took-in events through its own recording seam, `fakeWorktreeSeam` (`worktreeseam_integration_test.go:212`), which stays.
It changes in two steps:
- It drops `boardkit.InstallReplay` at `:204` with no other change: the Bolt pull row's commits already sit on paths no replayer claims (`moved.txt`, and `moved/bolt.txt` in the reconcile row), so no replay needs a board replayer.
- Its subtest `A clone leaves the prime rendered by the heddle seam` (`:328-347`) pins heddle's rendering, so it moves to `internal/heddleengine`'s external tests at its tier1, as `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam`.
  The moved body clones from the parent test's `hub`, so the new test first builds its own origin hub through `internal/hubforge`, then installs `heddleengine.Seam{}` through `fabricengine.InstallWorktreeSeam`, putting the one before back and calling no `t.Parallel`, as D13's sequential rule asks.
  It keeps its assertion that the clone's prime `CLAUDE.local.md` opens with `heddleengine.Marker`.
`internal/fabricengine/worktreeseam_integration_test.go` drops its `internal/heddleengine` and `internal/testkit/boardkit` imports.
It keeps two uses of `internal/fabriccli`, a package above fabric under D12, each filed as a board note:
its clone subtests' `CloneAndWire` and clone verb `Command`, left to the add-and-clone part (D9);
and the pull-warning subtest's run of the pull verb through `fabriccli.Command()` (`:469`), which pins the verb's printed line, left to the last part's guard.

`internal/fabriccore/doc.go` gains a paragraph: the Bolt pull's flow fetches with no lock, reads under the push and board write locks, and fast-forwards or replays, skipping a failed fetch, a dirty board and a diverged one; the hub pull's flow pulls the board, the prime and each local beam in turn.

**ImpactSummary:** the Bolt pull and the hub pull run as core flows with fields, action kinds and wording functions of their own; their callers across `beamcli`, `machinecli`, `adoptcli`, `battencli`, `boardengine`, `hubreconcile` and `fabriccli` see no change; one tier1 test goes, one seam test is added, one subtest moves to `internal/boardengine` and one to `internal/heddleengine`.

**Commit:** 8: fabric: run the Bolt pull and the hub pull as core flows
