verdict: fixed

## Parent changes

## Fixes

- 9063df6ca — `cmd/lym/crosscompile_test.go` failed vet with `undefined: cmd`: the merge put the task's `costkit.DiscountBuild(cmd.ProcessState)` after main's new per-module build loop, so the call now runs inside the loop, once per build.
- dc51b8a7d — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed on `internal/gatecli/doc.go` at 1008 lines, past the 1000-line cap, because the task's and main's doc additions together went over it; the Package time budget and Cost ratchet sections moved word for word into the new `internal/gatecli/budgetdoc.go`, and doc.go's one cross-reference to that section no longer says "below".
