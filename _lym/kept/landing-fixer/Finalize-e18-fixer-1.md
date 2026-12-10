verdict: fixed

## Parent changes

## Fixes

- `4cbfe392d` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/fabriccli/fabric.go` had grown to 1040 lines, past its 1036-line entry. Two multi-line literals now fit on one line each, which brings the file to 1034 lines, and the entry in `cmd/lym/filelength_test.go` is lowered to 1034.
