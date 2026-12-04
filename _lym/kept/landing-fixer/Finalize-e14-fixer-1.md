verdict: fixed

## Parent changes

## Fixes

- `d090f212e` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/gateslot/runlog.go` had grown to 1041 lines, past its ratchet entry of 1038, through the branch's `ToolchainCrash` field. The commit groups the budget-line constants into one `const` block, which brings the file to 1038 lines without changing behaviour. The test passes in tier 2 on the farm.
