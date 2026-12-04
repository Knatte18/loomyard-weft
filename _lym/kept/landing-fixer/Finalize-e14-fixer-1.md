verdict: fixed

## Parent changes

## Fixes

- `63fe49dca` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/gatecli/doc.go` was 1038 lines, past its ratchet of 1035. The five-line soft core-file limit note is folded into two lines that keep its meaning, bringing the file back to 1035 lines; the test passes under the tier-2 gate.
