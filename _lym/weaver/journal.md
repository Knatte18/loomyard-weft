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
