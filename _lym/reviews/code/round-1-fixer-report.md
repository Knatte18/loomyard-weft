---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal adds the record part only when no other part names the slug, so a write that changes another field and replaces the record would drop the replacement from its net change; the part is appended whenever the record bytes differ, and not at all for identical bytes. The same flag is also set by StoreDecisionRecord, the second writer that replaces a record."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Bolt.Push hands each loss to its caller, so a later boardengine.Sync sees none and the proposed sequence records no line; one row drives boardengine.Sync alone and asserts exactly one replay-lost line naming the entry, and that its commit reaches origin."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The replayer name rides on fabriclayout.ReplayFinding, filled by ReplayVerdict, instead of parallel slices and a ReplayLoss field, so no list has to stay index-aligned and no conversion between result types changes."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- **F1:** `Board.recordReplaced` is set by `UpsertTaskWithRecord` and `StoreDecisionRecord` when a stored record's bytes change, and `boardWriteDraft` names the replacement.
  - `TestUpsertTaskWithRecord_ReplacesRecordWithPayload`: red-checked with the flag unset, found no replacement events.
  - `TestStoreDecisionRecord/RepeatWithNewBytesOverwrites`: red-checked with the flag unset, found no replacement events.
- **F2:** new row `TestBoltReplayByEntry/EventRecordAppendsOfBothMachinesMergeByLine`. `boardkit.InstallReplay` already registers the record's replayer for this fixture.
  - Red-checked with that registration removed: the push stopped on a conflict on the record file.
- **F3:** new row `TestPush_BoardReplay/ABoardSyncWhoseReplayLosesALocalFieldRecordsTheLossOnceAndPushesIt`. The board replay reports the field as lost, not as a conflict.
  - Red-checked with the sync's append given no losses: found no `replay-lost` event.
- **F4:** the pre-run guard requires `hubevents.Replayer`.
  - `TestPersistentPreRunE_InstallsSeams`: red-checked with the registration removed from `main.go`, found 0 registrations.
- **F5:** the record's replayer is registered beside the board's in the named boardengine integration tests. No assertion changed.
- **F6:** a replay loss names its replayer, and only the board replayer's findings are filed under a board entry.
  - `TestAppendReplayLossesNamesABoardEntryForTheBoardsFindingsAlone`: red-checked with the replayer condition removed, the heddle finding took the board entry.
  - `TestReplayFlow/Verdict_DoneBoltReplayWithASeedAndAByEntryCommit`: red-checked with the name left unfilled, the verdict's finding had no replayer.
- **F7:** each draft of an append is stamped a nanosecond after the one before it.
  - `TestRecorderAppends/TheDraftsOfOneAppendReadBackInTheirOrder`: red-checked with the offset zeroed, the events read back shuffled.
- **F8:** `**Blast radius:** hub` in the change description, with the reasons under it and the other sections brought up to the fixes. `lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, `StoreDecisionRecord` replaces a record with no event: fixed as proposed.
- fix-consistency, LOW, stale `boltreplay_integration_test.go` header and test comment: fixed as proposed.
- fix-consistency, LOW, stale `events_test.go` header: fixed as proposed.
- fix-consistency, LOW, change description lags F1 and F6: fixed as proposed.
- fix-proposal, LOW, blast-radius prose argues only a board-wide reach: fixed as proposed.
- fix-affected-set, MEDIUM, `StoreDecisionRecord` replaces a record with no event: fixed as proposed (same as the consistency finding).
- fix-affected-set, LOW, change description is stale: fixed as proposed (same as the consistency finding).

## Gate repair

The round's gate refused two test comment lines of 120 characters or more, in `internal/boardengine/events_test.go` and `internal/boardengine/recordupsert_test.go`.
Each is split into two sentences, one per line.
The change is to comments only.

## Verification

After the gate repair, tier0 over `internal/boardengine` passed.

Before it, the last run of tiers 0 and 1 over `boardengine`, `hubevents`, `fabriccore`, `fabriclayout`, `fabricengine`, `heddleengine`, `beamcli`, `battencli` and `cmd/lym` ran 5447 tests: 5446 passed and one failed.

The failure is `cmd/lym` `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`: `internal/hubevents.ReadSpan` (`internal/hubevents/event.go:237`) is reached by no main package.
No finding of this review covers it, and no fix of this round changes any production caller of `ReadSpan`.
The decision record's `Exports` line keeps the span reader for `hub-event-writers` and `hub-event-digest`.
It is left unfixed: the ways to pass the guard are an entry in `testOnlyCodeAllowed`, whose temporary kind is defined for farm parts only, or a production caller, which belongs to those later parts.
The test is marked `//lym:only upkeep`.

## Disputed

## Deferred

## Rulings
