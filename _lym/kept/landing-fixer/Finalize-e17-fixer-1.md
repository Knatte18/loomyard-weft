verdict: fixed

## Parent changes

## Fixes

- 2ae76e9d9 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/fabriccli/fabric.go` was 1129 lines, one past its ratchet entry of 1128; the reconcile refusal comment in `runReconcile`, which the task had split across three lines, is folded back to two lines with the same meaning (the old layout or a killed clone leaves the hub without its Bolt repository), bringing the file to 1128 lines. The test passes in tier 2.
