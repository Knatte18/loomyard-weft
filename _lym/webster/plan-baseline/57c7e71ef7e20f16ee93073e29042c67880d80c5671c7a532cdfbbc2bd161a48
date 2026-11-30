# Card 6 — replay-classification

**Create:**
- `plan:internal/fabriccore#IsSeedCommit` -> `func IsSeedCommit(message string, paths []string) bool`
- `plan:internal/fabriccore#EndedRunSlug` -> `func EndedRunSlug(paths []string, runDirs map[string]string) (string, bool)`
- `plan:internal/fabriccore#RunsAllEnded` -> `func RunsAllEnded(runs []string, ended map[string]string) bool`
- `plan:internal/fabriccore#ClaimedAsideSlug` -> `func ClaimedAsideSlug(ledgerName, replayerName, entry string) string`
- `plan:internal/fabriccore#ReplayCommit` -> `type ReplayCommit struct`
- `plan:internal/fabriccore#ReplayFacts` -> `type ReplayFacts struct`
- `plan:internal/fabriccore#ReplayResult` -> `type ReplayResult struct`
- `plan:internal/fabriccore#FieldReplayAhead` -> `const FieldReplayAhead Field = "replay_ahead"`
- `plan:internal/fabriccore#FieldFinalizePair` -> `const FieldFinalizePair Field = "finalize_pair"`
- `plan:internal/fabriccore#FieldFinalizeParent` -> `const FieldFinalizeParent Field = "finalize_parent"`
- `plan:internal/fabriccore#FieldFinalizePrime` -> `const FieldFinalizePrime Field = "finalize_prime"`
- `plan:internal/fabriccore#FieldReplayCommits` -> `const FieldReplayCommits Field = "replay_commits"`
- `plan:internal/fabriccore#FieldReplayBaseline` -> `const FieldReplayBaseline Field = "replay_baseline"`
- `plan:internal/fabriccore#FieldReplayEnd` -> `const FieldReplayEnd Field = "replay_end"`
- `plan:internal/fabriccore#ActionSetAsideTag` -> `const ActionSetAsideTag ActionKind = "set_aside_tag"`
- `plan:internal/fabriccore#ActionReplayPick` -> `const ActionReplayPick ActionKind = "replay_pick"`
- `plan:internal/fabriccore#ActionByEntryApply` -> `const ActionByEntryApply ActionKind = "by_entry_apply"`
- `plan:internal/fabriccore#ActionByEntryCommit` -> `const ActionByEntryCommit ActionKind = "by_entry_commit"`
- `plan:internal/fabriccore#ActionReplayRestore` -> `const ActionReplayRestore ActionKind = "replay_restore"`
- `plan:internal/fabriccore#OutcomeReplayDirty` -> `const OutcomeReplayDirty OutcomeClass = "replay_dirty"`
- `plan:internal/fabriccore#ReplayRule` -> `func ReplayRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#ReplayVerdict` -> `func ReplayVerdict(snapshot Snapshot) ReplayResult`
- `plan:internal/fabriccore_test#TestReplayClassification` -> `func TestReplayClassification(t *testing.T)`
- `plan:internal/fabriccore_test#TestReplayFlow` -> `func TestReplayFlow(t *testing.T)`
- `plan:internal/fabricengine#runReplay` -> `func runReplay(rec *Mutations, l *lymcwd.Location, dir, upstream string, ended EndedSet, store fabriccore.Store) (fabriccore.Snapshot, ReplayOutcome, error)`
- `plan:internal/fabricengine#ReplaySnapshotForTest` -> `func ReplaySnapshotForTest(l *lymcwd.Location, dir, upstream string, ended EndedSet, store fabriccore.Store) (fabriccore.Snapshot, ReplayOutcome, error)`
- `plan:internal/fabricengine#RunDirForTest` -> `func RunDirForTest(l *lymcwd.Location, slug string) string`
- `plan:internal/fabricengine_test#fakeRunLedger` -> `type fakeRunLedger struct`
- `plan:internal/fabricengine#TreeStatusRelForTest` -> `func TreeStatusRelForTest(runID string) (string, error)`
- `plan:internal/boardengine_test#TestBoltReplayByEntry` -> `func TestBoltReplayByEntry(t *testing.T)`
- `plan:internal/heddleengine_test#TestBoltReplayOfHeddleEntries` -> `func TestBoltReplayOfHeddleEntries(t *testing.T)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#replayWeft`
- `internal/fabricengine#replayBolt`
- `internal/fabricengine#replayClaimedCommit`
- `internal/fabricengine#outcomeClassOf`
- `internal/fabricengine_test#TestRecordsReplay`
- `internal/fabricengine_test#TestBoltReplayers`
- `internal/fabricengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay`

**Delete:**
- `internal/fabricengine#IsSeedCommit`
- `internal/fabricengine#underSubtree`
- `internal/fabricengine#endedRunSlug`
- `internal/fabricengine#runDirectorySlug`
- `internal/fabricengine#runsAllEnded`
- `internal/fabricengine#boltStep`
- `internal/fabricengine/seedsignature_test.go`
- `internal/fabricengine_test#oneRepoBoardSlugs`

**Uses:**
- `internal/fabriccore#RefuseUnsupplied`
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `plan:internal/fabriccore#FinalizeEnteredByPair`
- `plan:internal/fabriccore#FinalizeEnteredByPrime`
- `internal/fabricengine#withoutFinalizeEntered`
- `internal/fabricengine#parentHoldsTaskWork`
- `internal/fabricengine#cherryPickOnto`
- `internal/fabricengine#setAsideTag`
- `internal/fabricengine#WithoutBoltReplayersForTest`
- `internal/fabricengine#ReplayBoltForTest`
- `internal/fabricengine#ReplayWeftForTest`
- `internal/fabricengine/doc.go`

**Intent:** Run the records replay as a core flow through `runReplay`, which `replayWeft` and `replayBolt` drive with their signatures kept, so the engine keeps only the replay's reads, its guarded effects and its tags (D2, D3, D4, D6, the parent's added entry "Plan keeps D2 and D3 rule shape for every verb").
The card also makes the D12 moves of the replay tests that drive `internal/boardengine`, `internal/testkit/boardkit` or `internal/heddleengine`.

**Rules.**
- `IsSeedCommit` is today's `fabricengine.IsSeedCommit` with its private `underSubtree`, unchanged: a first line `lym: seed <subtree> (<label>)` and every path under the stencils or specs subtree, read from `fabriclayout`.
  It has no caller outside `internal/fabricengine` (search: `grep -rn 'IsSeedCommit(' --include=*.go .`), and `replayBolt` is its one caller there, so the engine's copy goes.
  Deleting it falsifies `stencilcommit.go`'s file comment, which names the test for a droppable seed commit among the file's contents;
  the deletion drops that clause from the comment.
- `EndedRunSlug` is today's `endedRunSlug` and `runDirectorySlug` together: `runDirs` maps each ended slug to its run directory, a records-repository-relative slash path.
  It returns the slug of the first path's directory, checking slugs in sorted order as today, and reports true only when every path lies under some ended run's directory; an empty path list or an empty map reports false.
- `RunsAllEnded` is today's `runsAllEnded`.
- `ClaimedAsideSlug` is the set-aside slug of a claimed commit whose replayer reported a loss or a refusal: the finding's entry when `replayerName` is the ledger's, and `replayer/<name>` otherwise, as `replayClaimedCommit`'s `asideFor` words it.
  A ledger finding with an empty entry returns an empty slug, which `setAsideTag` turns into `replayer/<ledger name>`, as today.

**The flow.** `ReplayFacts`, the snapshot's new `Replay` field, holds what the engine hands the flow:
the `Store` (`StoreRecords` for a weft worktree, `StoreBolt` for the Bolt checkout), the upstream ref, the ended set and the ledger's name;
and what the phases read: the upstream SHA, the start tip, the commits ahead oldest first as `ReplayCommit`s, the merge base, the live set, each run directory, the baseline and the end tip, with a flag per read and, for the baseline and the end tip, the error of a read that failed.
A `ReplayCommit` holds the SHA, message, paths, first parent, each path's claiming replayer name and, for a commit whose every path a replayer claims, the runs the ledger says it touches.
The replay takes no lock of its own: its callers hold the push and write locks today's code holds, so every phase is `PhaseUnderLock` and `runReplay` passes no lock function.
`ReplayRule`:

1. With no phase read, it asks for `FieldReplayAhead`: the upstream SHA, the start tip and the commits ahead, none when upstream holds nothing the branch lacks, as `replayAhead` reads them, and for `StoreBolt` the merge base, read only when a commit is ahead.
   No commit ahead answers nothing, and the verdict replays nothing.
2. When the ended set holds a slug that is not `EndedHandedOver`, it asks for `FieldSeams` and refuses through `RefuseUnsupplied(snapshot, SeamRunRecordPaths, SeamStatusCodec)`, card 5's refusal, before any tag or branch move.
   It then narrows the set to the runs this machine's own landing has not reached, one such slug at a time in sorted order:
   it asks `FieldFinalizePair`, whether the pair stands and its status rows at `RunRecordPaths.StatusFile` of the self run through `StatusCodec.Rows`, and asks `FinalizeEnteredByPair`;
   an `askParent` answer asks `FieldFinalizeParent`, `parentHoldsTaskWork`;
   a slug not entered by then asks `FieldFinalizePrime`, the prime's status rows at the slug, and asks `FinalizeEnteredByPrime`.
   A read that fails counts the run as entered, and the engine logs it at Warn with today's text, as `finalizeEntered` does; an entered run leaves the set, logged as today.
   An ended set with no such slug is its own live set and reads none of these.
   `withoutFinalizeEntered` keeps serving the origin reconcile's `readOriginEnded` over the same reads and rules.
3. It asks for `FieldReplayCommits`: each ahead commit's detail; for `StoreBolt` each path's claimant and, for a commit every path of which is claimed, its parent and ledger runs (`commitLedgerRuns`), the ledger read only once such a commit is found, so `ErrReplayerMissing` returns before the branch moves, as today;
   for `StoreRecords` each live slug's run directory, the anchor joined with `RunRecordPaths.RunDirRel`.
4. It classifies each commit, oldest first.
   For `StoreRecords`, a commit `EndedRunSlug` places under a live run is set aside, and every other is picked.
   For `StoreBolt`, a commit `IsSeedCommit` names is dropped;
   a commit whose every path is claimed is set aside under its first run when `RunsAllEnded` holds and it touches no other replayer's path, and is otherwise a by-entry step;
   every other commit is picked.
   It lists one `ActionSetAsideTag` per set-aside commit, in order (`Store`, `Ref` the slug, `SHA` the commit), then `ActionReplayPick` (`Store`, `SHA` the upstream).
5. Once the pick is done, `StoreRecords` reads nothing more and the flow is done, as `replayWeft` reads nothing after `cherryPickOnto`.
   `StoreBolt` asks for `FieldReplayBaseline`, the tip after the picks and the worktree's changed files, for every replay, with or without a by-entry step, as `replayBolt` reads them today.
   Then, per by-entry step in order, it lists `ActionByEntryApply` (`Store`, `SHA` the commit), whose result it branches on, so the list ends there (D3).
   It then lists an `ActionSetAsideTag` when the step sets its original aside, under its first run when `RunsAllEnded` holds and otherwise under `ClaimedAsideSlug` of the first loss or refusal, and an `ActionByEntryCommit` (`Store`, `SHA`, `Message` the original's) unless every replayer reported the commit empty.
   Once every step is done it asks for `FieldReplayEnd`, the end tip.
   That reader records `KindCommitsDropped` for the seed commits before it reads the end tip, so a failed end read still records it, as `replayBolt` does today.
6. A failed `ActionSetAsideTag` or `ActionReplayPick` ends the flow with nothing more listed.
   Past the pick, a failed action, a failed `FieldReplayBaseline` read or a failed `FieldReplayEnd` read lists `ActionReplayRestore` (`Store`, `SHA` the start tip), and the flow ends once it ran.
   The reader keeps a failed baseline or end read's error in `ReplayFacts` and returns nil, so `runRule` does not end the flow on it and the rule is asked to restore;
   the verdict returns that error as the replay's, a refused restore joined into it, as `restoreOnFailure` does.

The runners are today's code: `ActionSetAsideTag` is `setAsideTag`, whose check of a tag already on another commit stays at execution (D4);
`ActionReplayPick` is `cherryPickOnto` under `replayRequest` over every ahead commit's paths, so `destroy.go`'s dirtiness check runs at execution, and it keeps the dropped commits and conflicting paths in the flow's facts;
`ActionByEntryApply` is the replayer loop of `replayClaimedCommit`, reading each file's base, before and after bytes and keeping each replayer's lost, refused and empty answers in the facts;
`ActionByEntryCommit` stages the changed files outside the baseline and commits them with the original message;
`ActionReplayRestore` is `restoreReplayTip`.
`replayClaimedCommit` is split into the last two runners, and `boltStep` goes with it.
`outcomeClassOf` maps `ErrReplayDirty` to `OutcomeReplayDirty`, ahead of its destructive-refusal case;
`ErrReplayConflict` already maps to `OutcomeReplayConflict`.
No runner of another flow returns `ErrReplayDirty`: the records push's retry (`pushclassified.go`) and the origin reconcile's moves (`originreconcilemoves.go`) each turn it into their own answer, so their rules meet no new class.

`ReplayVerdict` returns the `ReplayResult`: replayed, dropped and set-aside commits with their tags, conflicts, lost and refused findings, the seed commits dropped, whether the tip moved past the picks, and the class of the action that stopped the flow or the error of the baseline or end read that did.
`runReplay` maps it to today's `ReplayOutcome` and error, returning `ErrReplayConflict`, `ErrReplayDirty` and every other error with today's text, a refused restore joined into it.
Once a Bolt flow ends done it records `KindRepoAdvanced` when the end tip differs from the tip after the picks, as `replayBolt` does today (D4, D5); `KindCommitsDropped` is the `FieldReplayEnd` reader's, as step 5 says.
`replayWeft` and `replayBolt` keep their signatures, their doc comments and their mutation entries, and call `runReplay` with their store;
`ReplaySnapshotForTest`, in `export_test.go`, returns what `runReplay` returns.

What stays in the engine, and why: `CommitSeededStencils`' early return on an empty path list is a no-op guard on a write, and `BinaryLabel` renders the running binary from `internal/buildvcs`, which the core's closed import set leaves out; the replayer registry's claimant and run-ledger lookups are lookups over registered values, not rules.

**Tests.**
`TestReplayClassification` (tier0, parallel) takes the rows of `TestSeedCommitSignature`, whose file `seedsignature_test.go` holds nothing else and is deleted, and adds rows for `EndedRunSlug` (all paths under one run, a path outside every run, paths under two runs naming the first in sorted order, no paths, no ended runs), `RunsAllEnded` (empty runs, all ended, one live) and `ClaimedAsideSlug` (ledger entry, ledger finding with no entry, other replayer).
`TestReplayFlow` (tier0, parallel) walks `ReplayRule` through `checkFlow`:
the commits ahead asked first; nothing ahead ending with nothing replayed;
the seams asked for an ended slug and an unsupplied codec refused, naming `status_codec`; a handed-over slug alone asking none of the narrowing reads;
the pair's status asked, the parent read asked on an `askParent` answer, the prime's status asked for a slug not yet entered, a failed read counting as entered; the commits asked next;
a weft commit under a live run tagged and the rest picked, in that order; a Bolt seed commit dropped; a claimed commit of all-ended runs tagged; a Bolt replay with no by-entry step asking the baseline after the pick; a by-entry step asking the baseline, then the apply; a weft replay asking nothing after the pick;
a loss listing the tag then the commit; a refusal under another replayer naming `replayer/<name>`; an all-empty apply listing no commit; a failed by-entry commit listing the restore; a failed baseline read and a failed end read each listing the restore; a failed pick listing nothing;
the end tip asked last for a Bolt replay; and `ReplayVerdict` for a done weft replay, a done Bolt replay with a seed and a by-entry commit, a conflicted pick, a dirty pick and a refused restore.
Together they add about 0.1 seconds to a tier0 run.

The flow's seam tests, one per flow shape (D6):
- The weft shape (tags and a pick) is `TestRecordsReplay`'s `Weft` row `A run's commits are set aside under tags when the entry is done on origin and the rest replays`.
  It runs through `ReplaySnapshotForTest` and asserts the phases read (`under_lock` alone), the commits ahead and each commit's paths read on the real weft, and the tag and the pick run in that order, beside its end-state assertions.
- The by-entry shape is the `TestBoltReplayers` row `A replayer beside the board's that reports a loss has its kept change committed and the original tagged under its name`.
  It registers `fakeRunLedger` in place of the board's replayer: a run ledger and replayer of the test's own, implementing fabric's `RunLedger` and `BoltReplayer`, which claims `notes/ledger.json` and names no run for any commit.
  So the row's `notes/fake.json` commit, which `fakeReplayer` claims, is a by-entry step with no board replayer registered.
  It runs through `ReplaySnapshotForTest` with `StoreBolt` and asserts the phases read, each path's claimant, the baseline, and the apply, tag and commit run in that order, beside its end-state assertions.
  The board's and heddle's replayers' answers are their modules' own, so their tests below take no snapshot.

D12 moves, each keeping its tier1 and spelling no bare side name, as the vocabulary scan asks outside fabric's owner set:

- `TestRecordsReplay`'s `Bolt` group keeps in `internal/fabricengine` only the subtests that register no board or heddle replayer and pin fabric alone: a seed commit conflicting with origin being dropped, a commit touching a stencil file origin left alone being replayed by cherry-pick, and a non-board commit conflicting with origin stopping with `ErrReplayConflict`.
  Every other `Bolt` subtest needs the board's or heddle's replayer, and moves.
  Heddle's own, heddle entries replaying by entry, goes to `TestBoltReplayOfHeddleEntries` in `internal/heddleengine`'s external tests.
  The rest go to `TestBoltReplayByEntry` in `internal/boardengine`'s external tests: among them status commits from two machines replaying with `README.md` re-rendered, a field changed on both sides keeping origin's value and tagging the local commit, `board.json` and `heddle.json` applied by both replayers, a project file beside `board.json` and `README.md` replaying by entry, a body edit set aside with the run lock's refusal, a failed by-entry apply restoring the starting tip, and a refused restore after a failed by-entry apply.
- `An ended entry's local Bolt and prime-weft commits are set aside and the rest replays` (`replay_integration_test.go:928`) is split.
  Its board half becomes a `TestBoltReplayByEntry` row over `(*Bolt).Pull`, with `neve` ended on origin's ledger through `boardkit` before the pull.
  Its weft half needs no successor: the kept `Weft` row `A run's commits are set aside under tags when the entry is done on origin and the rest replays` asserts the same set-aside of a run's prime-weft commit and replay of the rest, and the change description names it.
- Each moved row builds its two checkouts through `internal/hubforge` and `boardkit` and drives the replay through the public `fabricengine.(*Bolt).Pull` on a board both machines moved, asserting the same board files, tags and logs.
  A row that passed `ReplayBoltForTest` a hand-built ended map, such as one ending `neve` as done, instead ends that run on origin's ledger from the second checkout through `boardkit` before the pull, so the pull's own ended-set read finds it.
  The row that sets a commit aside, the field changed on both sides, also passes `(*Bolt).Pull` a recorder of its own and asserts the `Mutations` its pull recorded as a literal list written against today's code, the set-aside tag's `tag_created` entry among them.
- `TestRecordsReplay`'s `Weft` group stays in `internal/fabricengine`, driving `ReplayWeftForTest` with its ended map given directly: its commits are records files only fabric reads, and an ended map of fabric's own type needs no run ledger.
  Its rows commit no hand-written shed status: in place of `statusJSON` at a literal `_lym/shed/neve/` path (`replay_integration_test.go:324`, `:371`), each commits opaque bytes in a notes file under the run directory `RunDirForTest(location, "neve")` names.
  `RunDirForTest`, in `export_test.go`, returns that directory as the replay reads it, the anchor joined with the installed `RunRecordPaths.RunDirRel`, so the row takes the seam `internal/hubforge` installed and installs none.
  The set-aside row's assertion that the replayed tip no longer tracks the run directory (`replay_integration_test.go:393`, today `gitkit.LsFiles(t, weft, "_lym/shed/neve")`) reads that same directory, so it still fails when the replay keeps the run's files.
  The conflict row's file, today `_lym/shed/run1/status.json`, moves to a records path of the row's own, `notes/status.md`.
  `statusJSON` then has no caller left in `internal/fabricengine` once card 5 moved the Finalize rows and the one-repository takeover subtest below dropped it, and it goes.
- `newRecordsFixture` drops `boardkit.InstallReplay` and `registerHeddleReplayer`, which go with heddle's row, and the file drops its `internal/heddleengine` and `internal/testkit/boardkit` imports.
  The board helpers `boardEntry`, `boardFileOf`, `withBoardTitle`, `withBoardStatus`, `withBoardCreated` and `boardTitles` stay in `replay_integration_test.go` with its `internal/boardengine` import:
  `pushclasses_integration_test.go:202` (`endEntryOnOrigin`) and `boltpullfirst_integration_test.go:451-464` still call them.
  `withBoardBody` has no caller left once the body-edit row moved, and it goes.
  Card 8 moves the `boltpullfirst` subtest at `:448` to `TestBoltReplayByEntry`, after which the helpers' one fabric caller is `pushclasses_integration_test.go`.
  That file's use of the board file is an instance D12 leaves to the last part's guard, filed as a board note.
- `TestBoltReplayers` keeps its three subtests that register no replayer or only a non-ledger one, which test fabric's registry alone, and the by-entry row above over `fakeRunLedger`;
  it drops `boardkit.InstallReplay`.
  `A ledger loss that names no entry tags the original under the ledger's replayer name`, whose `emptyEntryLedger` embeds `boardengine.FabricReplay`, moves as a row of `TestBoltReplayByEntry`, and the file drops `internal/boardengine` and `internal/testkit/boardkit`.
- `TestOneRepositorySecondMachine_AdoptPullAndReplay` stays in `internal/fabricengine/onerepository_lifecycle_integration_test.go`.
  Its subtests pin fabric alone: adoption, pull, the records-push replay, takeover landing, the live local branch, checkout, `PushWeft` and owner archives.
  Only `RejectedBoardPushReplaysOntoOrigin`, which pins the board replayer's by-entry merge, moves, as a row of `TestBoltReplayByEntry`, reading origin's board entries itself.
  `pairOnBoth` drops `boardkit.InstallReplay`: its rows' records commits sit on paths no run owns, so `weftEndedByOrigin` reads no run ledger.
  `TakeoverLandsTheEntryInTheNamespace` drops its `boardkit.InstallReplay` and its hand-written `statusJSON` at `shedrun.TreeRunFileRels`' path.
  In their place it commits opaque bytes, `{"kept":"as is"}` as `newTakeoverFixture` does, at the path the installed `RunRecordPaths.TreeStatusRel` names, read through `TreeStatusRelForTest` in `export_test.go`, so it installs no seam and stays in the parallel test.
  The file drops `internal/shedrun`; `oneRepoBoardSlugs`, and the `internal/boardengine` import with it, go once their one caller moved.
  The file keeps `internal/testkit/boardkit` for `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace`'s `ReconcileFetchesAMovedRecordsBranchIntoItsTrackingRef` (`:310`), which no card of this part touches;
  that call is an instance D12 leaves to the last part's guard, filed as a board note.

The change description lists each moved subtest and its new home, and each deleted one with the test that holds its rule.

**ImpactSummary:** the records replay becomes a core flow over its classification rules, with new action kinds and one outcome class, and one engine export with no outside caller goes; the replay keeps its behaviour for its callers in the pull, the Bolt pull, the records push's retry and the origin reconcile's moves, and its board and heddle tests move to the two modules they pin.

**Commit:** 6: fabric: run the records replay as a core flow and move its board tests to their modules
