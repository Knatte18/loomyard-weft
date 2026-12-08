verdict: fixed

## Parent changes

## Fixes

- b431b15a7 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/gatecli/doc.go` had 1002 lines, over the 1000-line cap. The commit folds the farm follow-up and unconfirmed re-run sentences of the package time budget section into fewer lines, with the same content, so the file is back to 1000 lines. The test passes under `lym gate test --tier 2 ./cmd/lym`.
