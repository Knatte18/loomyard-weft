# Card 3 — boardengine-sync-flow

**Create:**
- `internal/boardengine/broadrig_test.go`
- `plan:internal/boardengine_test#TestSyncFlow` -> `func TestSyncFlow(t *testing.T)`

**Delete:**
- `internal/boardengine/boardtest/sync_test.go`
- `internal/boardengine#TestSync_Scenario`
- `internal/boardengine#stepSyncSkipPushCommitsLocallyButDoesNotPush`
- `internal/boardengine#stepSyncDirtyBoardCommitsAndPushes`
- `internal/boardengine#stepSyncGitignoreIgnoresManifest`
- `internal/boardengine#stepSyncConcurrentCallSerializesOnBoardPushLock`
- `internal/boardengine#stepPusherSyncLeavesThePushOwedWhileThePushLockStaysHeld`
- `internal/boardengine#stepPusherSyncLeavesThePushOwedWhileTheWriteLockStaysHeld`
- `internal/boardengine#stepSyncBoardWriteCommitsEveryFileItMadeWithNoLockFile`

**Edit:**
- `internal/boardengine/boardtest/doc.go`

**After:**
- `1-boardengine-hold-judgement`
- `2-boardengine-sync-rules`

**Intent:** D5's sync flow, and D4's shared rig for `internal/boardengine`'s external test package.

`internal/boardengine/broadrig_test.go` is the rig, package `boardengine_test`, untagged: it holds support only, no test.
It holds the shared helpers the flows of this card and of the writer, push-replay and reconcile flow cards read with: counting a clone's commits and origin's, reading a ref, a board entry or the push ledger of a hub path, and dirtying a board file.
It holds no helper that builds a hub or a repository (D4): each flow calls `internal/hubforge` itself and takes `*hubforge.Hub` directly, as `internal/fabricengine/broadrig_test.go` does.

`TestSyncFlow` is tier1 in package `boardengine_test`, in the new file `internal/boardengine/syncflow_test.go`, one hub copied through `hubforge.CopyHub(t, hubforge.Shape{Anchor: "."})` and the prime records checkout as the board, steps run in order as serial subtests.
It merges `TestSync_Scenario` and `boardtest`'s `TestSync`, one step per behaviour both hold:
a dirty board commits and pushes and the push ledger entry is gone after (the `SettleOwedPush` path); a burst of writes coalesces into one commit; a clean tree is a no-op;
lock files and the render manifest are ignored; `BOARD_SKIP_GIT` is a no-op and `BOARD_SKIP_PUSH` commits locally only, each through `Sync`'s flags;
a concurrent `Sync` serializes on the board push lock; `PusherSync` leaves the push owed while the push lock, and then the board write lock, stays held, with the board's `Config.PushLockWait` shortened so the step waits no real time;
and a board write commits every file it made with no lock file left.
It calls no `t.Setenv`, since `Sync` takes the skip flags as arguments.

Deleted, each with its rule now in `TestSyncFlow`:
`TestSync_Scenario` and its seven `step*` functions, whose steps the flow holds one for one;
`internal/boardengine/boardtest/sync_test.go` whole, which holds `TestSync`, its fixture `syncFixture` with `newSyncRepo`, `dirty` and `syncConfig`, and the steps `stepSyncCommitsAndPushes`, `stepSyncCoalescesBurstIntoOneCommit`, `stepSyncCleanTreeIsNoOp`, `stepSyncIgnoresLockfiles`, `stepSyncSkipGitIsNoOp`, `stepSyncSkipPushCommitsLocallyOnly` and `stepSyncNothingPendingSkipsPushEntirely`, every one a step of the flow.
`boardtest` then keeps no hub test (D5).
`newBareRemote`, `newBoardRepo` and `writeBoardFile` stay in `sync_integration_test.go` for `buildOwnerFixture` until the push-replay flow card deletes their last user,
while `bareRemoteHead` and that file's `syncFixture` go with `TestSync_Scenario`.
`internal/boardengine/boardtest/doc.go` drops its pointer to `sync_test.go` and its claim of an `integration` build tag: the line says that `bench_cli_test.go`'s benchmarks run at tier1 through `tiergate.Require`, with no build tag.
It also drops the claim that each `*_test.go` of `internal/boardengine` unit-tests the source file beside it, which the cross-file flows make false.

Record each deleted test and step under the sync family in `.scratch/test-cut-figures.md`'s rule map, and write those rule-map lines into this card's commit message body.

**ImpactSummary:** Test-only, bar one package doc line: one tier1 flow replaces two tier1 sync tests across `internal/boardengine` and `boardtest`; no production code changes.
