# Card 5 — boardengine-push-replay-flow

**Create:**
- `plan:internal/boardengine_test#TestPushReplayFlow` -> `func TestPushReplayFlow(t *testing.T)`

**Delete:**
- `internal/boardengine#TestBoard_SetStatusPushed`
- `internal/boardengine#TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin`
- `internal/boardengine#TestBoardWrites_UnderTheSkipVariables`
- `internal/boardengine_test#TestPush_BoardReplay`
- `internal/boardengine_test#TestBoltReplay_UnderAReplacedBoardReplayer`
- `internal/boardengine_test#TestBoltReplayByEntry`

**Uses:**
- `internal/boardengine/broadrig_test.go`

**After:**
- `4-boardengine-writer-flow`

**Intent:** D5's push and replay flow over the pushed-status, push-replay and Bolt-replay tests, in package `boardengine_test`, tier1, in the new file `internal/boardengine/pushreplayflow_test.go`.

`TestPushReplayFlow` copies its hubs through `internal/hubforge`, from `hubforge.CopyHub` and the registrations `hubtemplates_integration_test.go` holds, and installs the replayer with `boardkit.InstallReplay` where the replaced-replayer rows need it.
Its rows:

- `SetStatusPushed` against an unreachable origin keeps the status commit local; a done mark lands after earlier writes on a moved origin;
- a prime's records push rejected after this machine's Finalize keeps the landing's commits; a board sync replay and a Bolt push deferred by the board lock;
- a parked push of a branch gone on origin does not recreate it; an unreachable origin restored during the backoff records nothing and pushes; pair pushes against origin's board;
- a board sync whose replay loses a local field records the loss once and pushes it; Bolt pulls under a replaced board replayer;
- from `TestBoltReplayByEntry`: board pulls of different entries both machines changed, over a real pull, whose merge outcome is `TestFabricReplay`'s existing row `DifferentEntriesChangedOnTheTwoSidesBothLand`, named so in the rule map;
  pulls of commits that also change the heddle store; event-record appends of both machines merged by line;
  a failed apply that restores the starting tip and keeps the set-aside tag; and a rejected board push replayed onto origin in a one-repository hub.

Its skip row is `SetStatusPushed` under `BOARD_SKIP_PUSH`, which commits the status with no push, the row D3 pins on `Board.writePushed`'s `b.skipGit || b.skipPush` branch (`internal/boardengine/board.go:488`).
The top-level test never calls `t.Parallel`.
The skip row runs as a serial subtest with `t.Setenv`.
The Bolt pulls under a replaced board replayer run as one serial subtest, which captures the log on its own `t`
and runs `TestBoltReplay_UnderAReplacedBoardReplayer`'s three steps as serial subtests over one hub, in their `runInOrder` order.
A comment names the process-wide replayer registry and logger as the state it touches.
The other rows run as parallel subtests of a group subtest that holds neither serial subtest.

Deleted, each with its rule held by a row above or by `TestFabricReplay`:
`TestBoard_SetStatusPushed`, `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin`, `TestBoardWrites_UnderTheSkipVariables` (its `SkipGitWritesTheOwnerWithNoCommit` row is the writer flow's skip row, its `SkipPushCommitsTheStatusOnly` row the skip row above),
`TestPush_BoardReplay` with its five subtests, `TestBoltReplay_UnderAReplacedBoardReplayer` and `TestBoltReplayByEntry` with its five subtests.
`TestApplySkipEnv` stays as the test of the environment fold.
The helpers these leave unused go with them, `openStatusBoard`, `newReplayedHub`, `buildOwnerFixture`, `newOwnerFixture`, `newBareRemote` and `newBoardRepo` among them,
and a test file the deletions empty is removed.
Record each deleted test and subtest under the push and replay family in `.scratch/test-cut-figures.md`'s rule map, and write those rule-map lines into this card's commit message body.

**ImpactSummary:** Test-only: one tier1 flow replaces six push, status and replay integration tests and their internal fixtures; no production code changes.
