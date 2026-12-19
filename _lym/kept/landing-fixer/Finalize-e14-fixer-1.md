verdict: fixed

## Parent changes

## Fixes

- c4de5fd0d — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because the merge left `internal/dobbyengine/doc.go` at 1005 lines, past the 1000-line cap; five wrapped doc lines are joined, with no change of meaning, so the file holds 1000 lines and the test passes.
