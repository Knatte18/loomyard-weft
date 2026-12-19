# Card 4 — boardengine-writer-flow

**Create:**
- `plan:internal/boardengine_test#TestConcurrentWriterFlow` -> `func TestConcurrentWriterFlow(t *testing.T)`
- `plan:internal/boardengine#SetHoldSetterBeforePush` -> `func SetHoldSetterBeforePush(boardDir string, hook func())`

**Delete:**
- `internal/boardengine#TestHoldWrites`
- `internal/boardengine#TestSetOwners`
- `internal/boardengine#TestRegisterMachine`

**Uses:**
- `internal/boardengine/broadrig_test.go`
- `internal/boardengine/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** D5's concurrent-writer flow over the owner, hold and registry writers as one table, in package `boardengine_test`, tier1, in the new file `internal/boardengine/writerflow_test.go`.

`TestConcurrentWriterFlow` copies one two-clone hub per row through `internal/hubforge` and calls the exported writers on one clone after the other clone pushed:
`SetOwners`, `WriteHold`, `WriteAdopt`, `FixHold`, `ClearHold` and `RegisterMachine`.
Its rows:

- each writer lands on origin before it returns; a rejected push meeting no new hold replays and lands;
- two clones adopting the same beam end with one owner and the loser refuses naming the winner;
- a `FixHold` rejected over a take-hold refuses naming the other machine; a `ClearHold` whose replay lost its removal refuses;
- a hold over another machine's stands and nothing is pushed;
- an owner write that loses to origin's competing write reports the entry in `OwnerWrite.Lost` (today `TestSetOwners`' `CompetingWriteLosesToOrigins`);
- a `Replace` write selects its entries after the pull (today `ReplaceSetSelectsAfterThePull`);
- the first owner write commits `board.json`, `README.md`, the board data file and the board page with the subject `board: owner neve for beamer` (today `ABeamOwnerIsCommittedWithTheRenderAndPushed`);
- an unreachable origin at the pull refuses with `ErrOwnerOriginUnreachable` and leaves the local head and `board.json` unchanged (today `Refusal_UnreachableOriginAtPull`);
- a transport failure at the push refuses with `ErrOwnerOriginUnreachable`, keeps the owner commit locally with origin at the seed, and calls `BackoffSleep` with 1s, 2s and 4s (today `Refusal_TransportFailureAtPush`);
- a dirty pull refuses naming `lym board sync` with the local board unchanged (today `Refusal_DirtyPull`);
- the four deferred-push rows of today's `TestSetOwners`, each with the board write lock held from `OwnerRequest.BeforePush` and released from `OwnerRequest.Sleep` on its numbered wait:
  `RetriedPushLands`, `OwnerPushHeldPastItsRetryLandsThroughABoardSync`, `OwnerSyncWhoseLockStaysHeldIsRetried` and `ClaimPushStillAheadIsKeptForTheBoardPusher`,
  each asserting the waits, origin's owners and the local state as the deleted rows do;
- a repeat `RegisterMachine` pushes nothing, and a second clone's `RegisterMachine` of a name its pulled registry holds is refused with a `*RegistrationError` naming `osl46` and leaves origin's head unmoved (today `TestRegisterMachine`);
- and `SetOwners` under `BOARD_SKIP_GIT` writes the owner with no commit, the row D3 pins on `SetOwners`'s `cfg.SkipGit || cfg.SkipPush` branch (`internal/boardengine/ownerset.go:190`).

The top-level test never calls `t.Parallel`, since `t.Setenv` panics under a parallel ancestor;
the skip row runs as a serial subtest that sets `BOARD_SKIP_GIT` with `t.Setenv`, and the other rows run as parallel subtests of a group subtest the skip row is not in.

`SetHoldSetterBeforePush` lives in `internal/boardengine/export_test.go`: it stores hook under boardDir in `holdSetterBeforePushHooks`, so the external flow plants another clone's write between a setter's commit and its push, as `TestHoldWrites` does in-package today.
The header of `export_test.go` gains the hold setters' before-push hook among what the file exposes.

Deleted, each with its rule held by a row above or by a pure-rule table:
`TestHoldWrites` and its subtests (the standing and repeat judgement now in `TestJudgeHoldWrite`),
`TestSetOwners` with its refusal and deferred-push rows (the wiring in the rows above, and the retry verdicts in `TestBoardWrite_PullAndPushOutcomes`' existing `APushThatReturned` rows
`AFirstPushLeftAheadIsRetried`, `AnOwnerWriteStillAheadAfterItsLastAttemptIsRefused`, `AClaimStillAheadAfterItsRetryIsLeftToTheBoardPusher` and `APushThatLandedEndsTheWrite`),
and `TestRegisterMachine` (which registration clashes in `TestRegistryCheck`'s existing rows `FirstRegistrationCopiesTheFilesFormerNames` and `RegistrationEqualToTheEntryChangesNothing`; the landing, the repeat and the pulled clash in the rows above).
A case of these tests that broke before or guards lost data keeps a row of its own here (D6).
Helpers only those tests used go with them.
`buildOwnerFixture`, `newOwnerFixture`, `newBareRemote`, `newBoardRepo` and `writeBoardFile` stay until the push-replay flow card deletes their last users,
and `installReplayers`, `unreachableOrigin` and `failOnSleep` stay for the tests of `statuspushed_integration_test.go` until that card deletes them.
A test file the deletions empty is removed: `holdwrite_integration_test.go`, whose `requireHoldRefusal` nothing then uses, and `registrysetter_integration_test.go`.
Record each deleted test and subtest under the writer family in `.scratch/test-cut-figures.md`'s rule map, and write those rule-map lines into this card's commit message body.

**ImpactSummary:** Test-only: one tier1 flow replaces three writer integration tests, and one test-only export joins `export_test.go`; no production code changes.
