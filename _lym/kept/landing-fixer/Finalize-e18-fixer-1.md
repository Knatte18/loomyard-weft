verdict: fixed

## Parent changes

## Fixes

- e628a0f8d — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/configcli/configcli.go` reached 1012 lines, past the 1000-line cap, after the task added the host-shell `lym config area` branch. The reconcile verb (`runReconcile`, `refreshBoardAfterReconcile`, `reconcileEnvelope`) moved unchanged into the new `internal/configcli/reconcile.go`, leaving configcli.go at 912 lines. The guard passes in tier 2, and the `./internal/configcli` tests pass in tier 0.
