verdict: fixed

## Parent changes

## Fixes

- e12b66fac — `internal/dobbyengine/doc.go` reached 1001 lines after the merge, because the task's two new bullets met main's one-line trim. That broke `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`. The fix joins the two lines of one description-rewrite sentence into a single 117-character line, which brings the file to the 1000-line cap; no doc content changed. The tier2 run of that test passes.
