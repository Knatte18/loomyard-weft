verdict: fixed

## Parent changes

## Fixes

- `7d2e6c23b` fixes `cmd/lym` `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/fabriccli/fabric.go` had grown to 1159 lines, past its ratchet entry of 1128. The reconcile envelope helpers (`hubConfigHeal`, `reconcileReport`, `failedReconcilePairs` and the way-forward helpers) move unchanged to the new `internal/fabriccli/reconcilereport.go`, and the ratchet entry drops to the file's new count of 1037. The guard passes at tier 2 and `./internal/fabriccli` passes at tier 0.
