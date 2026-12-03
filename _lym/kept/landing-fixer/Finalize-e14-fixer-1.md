verdict: fixed

## Parent changes

## Fixes

- `70cd32d41` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: it sets two ratchet entries to the files' lengths at the merge. `internal/landingshed/finalize.go` goes from 1810 to 1819, since main added 9 net lines. `internal/shuttleengine/run.go` goes from 2014 to 2018, since the file was already 2018 lines at the branch base. The commit has a `Loosened-Check` trailer for each entry, and `TestFileLength_*` passes in tier 2.
