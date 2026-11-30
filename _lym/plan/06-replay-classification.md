# Card 6 — replay-classification

**Create:**
- `plan:internal/fabriccore#IsSeedCommit` -> `func IsSeedCommit(message string, paths []string) bool`
- `plan:internal/fabriccore#EndedRunSlug` -> `func EndedRunSlug(paths []string, runDirs map[string]string) (string, bool)`
- `plan:internal/fabriccore#RunsAllEnded` -> `func RunsAllEnded(runs []string, ended map[string]string) bool`
- `plan:internal/fabriccore#ClaimedAsideSlug` -> `func ClaimedAsideSlug(ledgerName, replayerName, entry string) string`
- `plan:internal/fabriccore_test#TestReplayClassification` -> `func TestReplayClassification(t *testing.T)`
- `plan:internal/boardengine_test#TestBoltReplayByEntry` -> `func TestBoltReplayByEntry(t *testing.T)`
- `plan:internal/heddleengine_test#TestBoltReplayOfHeddleEntries` -> `func TestBoltReplayOfHeddleEntries(t *testing.T)`
- `plan:internal/boardengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay` -> `func TestOneRepositorySecondMachine_AdoptPullAndReplay(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#replayWeft`
- `internal/fabricengine#replayBolt`
- `internal/fabricengine#replayClaimedCommit`
- `internal/fabricengine_test#TestRecordsReplay`
- `internal/fabricengine_test#TestBoltReplayers`

**Delete:**
- `internal/fabricengine#IsSeedCommit`
- `internal/fabricengine#underSubtree`
- `internal/fabricengine#endedRunSlug`
- `internal/fabricengine#runDirectorySlug`
- `internal/fabricengine#runsAllEnded`
- `internal/fabricengine/seedsignature_test.go`
- `internal/fabricengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay`

**Uses:**
- `internal/fabricengine#Bolt.Pull`
- `internal/fabricengine#WithoutBoltReplayersForTest`
- `internal/fabricengine#ReplayBoltForTest`
- `internal/fabricengine#ReplayWeftForTest`
- `internal/fabricengine/doc.go`

**Intent:** Move the records replay's classification rules into `internal/fabriccore`, so the engine's replay keeps only its reads, its tags and its guarded picks (D6), and make the D12 moves of the replay tests that drive `internal/boardengine`, `internal/testkit/boardkit` or `internal/heddleengine`.

**Rules.**
- `IsSeedCommit` is today's `fabricengine.IsSeedCommit` with its private `underSubtree`, unchanged: a first line `lym: seed <subtree> (<label>)` and every path under the stencils or specs subtree, read from `fabriclayout`.
  It has no caller outside `internal/fabricengine` (search: `grep -rn 'IsSeedCommit(' --include=*.go .`), and `replayBolt` is its one caller there, so the engine's copy goes, and `stencilcommit.go`'s file comment stops naming the test for a droppable seed commit.
- `EndedRunSlug` is today's `endedRunSlug` and `runDirectorySlug` together: `runDirs` maps each ended slug to its run directory, a records-repository-relative slash path.
  It returns the slug of the first path's directory, checking slugs in sorted order as today, and reports true only when every path lies under some ended run's directory; an empty path list or an empty map reports false.
  `replayWeft` builds `runDirs` once from the narrowed ended set, joining the anchor with `RunRecordPaths.RunDirRel` as card 5's `runDirectorySlug` does, and asks `EndedRunSlug` per commit.
- `RunsAllEnded` is today's `runsAllEnded`.
- `ClaimedAsideSlug` is the set-aside slug of a claimed commit whose replayer reported a loss or a refusal: the finding's entry when `replayerName` is the ledger's, and `replayer/<name>` otherwise, as `replayClaimedCommit`'s `asideFor` words it.
  A ledger finding with an empty entry returns an empty slug, which `setAsideTag` turns into `replayer/<ledger name>`, as today.

`replayWeft`, `replayBolt` and `replayClaimedCommit` keep their signatures, order of reads, tags and picks, and their mutation entries (D4, D5), calling the core for each judgment.

What stays in the engine, and why: `CommitSeededStencils`' early return on an empty path list is a no-op guard on a write, and `BinaryLabel` renders the running binary from `internal/buildvcs`, which the core's closed import set leaves out; the replayer registry's claimant and run-ledger lookups are lookups over registered values, not rules.

**Tests.**
`TestReplayClassification` (tier0, parallel) takes the rows of `TestSeedCommitSignature`, whose file `seedsignature_test.go` holds nothing else and is deleted, and adds rows for `EndedRunSlug` (all paths under one run, a path outside every run, paths under two runs naming the first in sorted order, no paths, no ended runs), `RunsAllEnded` (empty runs, all ended, one live) and `ClaimedAsideSlug` (ledger entry, ledger finding with no entry, other replayer).
It adds about 0.05 seconds to a tier0 run.

D12 moves, each keeping its tier1 and spelling no bare side name, as the vocabulary scan asks outside fabric's owner set:

- `TestRecordsReplay`'s `Bolt` group keeps in `internal/fabricengine` only the subtests that register no board or heddle replayer and pin fabric alone: a seed commit conflicting with origin being dropped, a commit touching a stencil file origin left alone being replayed by cherry-pick, and a non-board commit conflicting with origin stopping with `ErrReplayConflict`.
  Every other `Bolt` subtest needs the board's or heddle's replayer, and moves.
  Heddle's own, heddle entries replaying by entry, goes to `TestBoltReplayOfHeddleEntries` in `internal/heddleengine`'s external tests.
  The rest go to `TestBoltReplayByEntry` in `internal/boardengine`'s external tests: among them status commits from two machines replaying with `README.md` re-rendered, a field changed on both sides keeping origin's value and tagging the local commit, `board.json` and `heddle.json` applied by both replayers, a project file beside `board.json` and `README.md` replaying by entry, a body edit set aside with the run lock's refusal, a failed by-entry apply restoring the starting tip, and a refused restore after a failed by-entry apply.
- Each moved row builds its two checkouts through `internal/hubforge` and `boardkit` and drives the replay through the public `fabricengine.(*Bolt).Pull` on a board both machines moved, asserting the same board files, tags and logs.
  A row that passed `ReplayBoltForTest` a hand-built ended map, such as one ending `neve` as done, instead ends that run on origin's ledger from the second checkout through `boardkit` before the pull, so the pull's own ended-set read finds it.
- `TestRecordsReplay`'s `Weft` group stays in `internal/fabricengine`, driving `ReplayWeftForTest` with its ended map given directly: its commits are records files only fabric reads, and an ended map of fabric's own type needs no run ledger.
  `newRecordsFixture` drops `boardkit.InstallReplay`, and the file drops its `internal/boardengine`, `internal/heddleengine` and `internal/testkit/boardkit` imports.
- `TestBoltReplayers` keeps its three subtests that register no replayer or only a non-ledger one, which test fabric's registry alone, and drops `boardkit.InstallReplay` and `boardengine.FabricReplay`.
  Its two subtests that register the board's replayer beside another move as rows of `TestBoltReplayByEntry`, the ledger loss naming no entry among them.
- `TestOneRepositorySecondMachine_AdoptPullAndReplay` moves whole from `internal/fabricengine/onerepository_lifecycle_integration_test.go` to `internal/boardengine`'s external tests, keeping its assertions: it pins a second machine's pull replaying the board's records through the board's replayer, and imports `internal/boardengine`, `boardkit` and `internal/shedrun`.

The change description lists each moved subtest and its new home.

**ImpactSummary:** four classification rules move to the core and one engine export with no outside caller goes; the replay keeps its behaviour, and its board and heddle tests move to the two modules they pin.

**Commit:** 6: fabric: move the replay's classification into the core and its board tests to their modules
