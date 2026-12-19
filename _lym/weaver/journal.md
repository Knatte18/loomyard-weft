## Batch 01-boardengine-hold-judgement, attempt 1

Before figures and the rule map are in .scratch/test-cut-figures.md. Git calls were measured with
`lym gate test --tier 1 --host local --no-carry ./<package>` (without --no-carry the run is carried and runs nothing),
and `lym gate report` piped through jq on `.package_costs[]` with tier 1.
Package arguments need the leading "./".
A tier0 table adds to the test count, and the card gate fails until
`lym gate baseline raise <full package path> --reason <why>`; raised for internal/boardengine and internal/slackengine.
internal/boardengine/broadrig_test.go is the shared rig of the external test package; mustGetEntry (sketch_test.go) and
tipOf already exist there. newBareRemote, newBoardRepo and writeBoardFile stay in sync_integration_test.go.

Reads:
- `internal/boardengine/broadrig_test.go`: rig helpers: commitCount, refOf, boardEntryAt, boardLedgerEntry, dirtyBoardFile
- `internal/boardengine/syncflow_test.go`: TestSyncFlow, one hub from hubforge.CopyHub with PrimeRecords pushed to set upstream
- `internal/boardengine/holdwrite.go`: WriteHold, the pure judgeHoldWrite, the hold setters
- `internal/boardengine/sync.go`: Sync, settleOwedPush, owedEntryStands, syncStepProgressed, PusherSync, syncBoard

## Batch 04-boardengine-writer-flow, attempt 1

Cards 4 to 6 committed; the batch gate passed. Rule-map lines for the writer, push/replay and reconcile families are in .scratch/test-cut-figures.md.
The owner fixtures (ownerset_integration_test.go, sync_integration_test.go, statuspushed_integration_test.go) are gone.
The writer flow seeds its board with the `writerHub` registration in writerflow_test.go; `otherMachineEdits` there writes as a second clone.
The push and replay flow's pair-push and Bolt-pull rows are still in pushreplay_integration_test.go and boltreplay_integration_test.go,
now as unexported row functions (`pairPushRows`, `boltReplayByEntryRows`, `replacedBoardReplayerRows`) that pushreplayflow_test.go runs;
those two files hold no top-level test. `tipOf` and `failedPushes` stay in pushreplay_integration_test.go.
`newReplayedHub` became `replayedOn(t, hub)`, so each call site copies its own hub.
The reconcile flow's rows are unexported functions in originreconcileflow_test.go; the pair publishing, board entry and run record helpers
are in hubtemplates_integration_test.go.

Reads:
- `internal/boardengine/writerflow_test.go` lines 25-120: deadOrigin, the writerHub seed, otherMachineEdits and requireHoldRefusal
- `internal/boardengine/pushreplayflow_test.go`: TestPushReplayFlow: status-write rows and the calls into the pair-push and Bolt-pull row functions
- `internal/boardengine/hubtemplates_integration_test.go`: hub registrations and the publishing, entry JSON and run record helpers
- `internal/boardengine/broadrig_test.go`: commit counts, refs, board entries, push ledger and dirtying a board file
