# Card 3 — boardengine-table-folds

**Edit:**
- `internal/boardengine#TestFabricReplay`

**Intent:** The folds of D3 for `internal/boardengine`: rules already pure gain the table rows the cases cards 5 and 6 drop need, and no production code changes.

- `TestFabricReplay`, over `FabricReplay.Apply`, gains the by-entry merge row `TestBoltReplayByEntry`'s subtest `BoardPullsOfDifferentEntriesBothMachinesChanged` (`internal/boardengine/boltreplay_integration_test.go:365`) proves through a pull:
  one machine's change to one entry and the other machine's change to another entry are both kept, with no loss.
  The row states the base, origin and commit entries and the merged entries as the literals that subtest asserts; when an existing `replayRow` already holds those inputs and that outcome, the card adds none and names that row in the rule map instead.
  The other subtests of `TestBoltReplayByEntry`, the heddle-store pull, the event record's line merge, the failed apply and the rejected push in a one-repository hub, turn on git and replayers other than `FabricReplay.Apply`, so card 6's flow holds them as rows.
- `afterOwnerPush` and `Registry.Check` gain no row: the retry outcomes `TestSetOwners` and `TestHoldWrites` prove already sit in `TestBoardWrite_PullAndPushOutcomes`' `APushThatReturned` rows
  `AFirstPushLeftAheadIsRetried`, `AnOwnerWriteStillAheadAfterItsLastAttemptIsRefused`, `AClaimStillAheadAfterItsRetryIsLeftToTheBoardPusher` and `APushThatLandedEndsTheWrite` (`internal/boardengine/ownerplan_test.go:496-501`),
  and the registration outcomes `TestRegisterMachine` proves sit in `TestRegistryCheck`'s rows `FirstRegistrationCopiesTheFilesFormerNames` and `RegistrationEqualToTheEntryChangesNothing` (`internal/boardengine/registrysetter_test.go:78`, `:111`).
  Cards 5 and 6 name those rows in the rule map.

The new row takes its expected values from the literals the integration case asserts today, never from the function under test.
It adds about 0.1 seconds to one tier0 run.

**ImpactSummary:** Test-only: one existing tier0 table gains at most one row; no production code, signature or other test changes.
