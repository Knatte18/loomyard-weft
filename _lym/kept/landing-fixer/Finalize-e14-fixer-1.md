verdict: fixed

## Parent changes

## Fixes

- `a78931eb1` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/gatecli/doc.go` was 1038 lines, past its ratchet entry of 1035. The task's three stays-local lines fold into one, and the `gate.tiers.<tier>.farm: false` sentence pair folds into one sentence of the same meaning, bringing the file to 1035 lines. The test passes under tier 2.
