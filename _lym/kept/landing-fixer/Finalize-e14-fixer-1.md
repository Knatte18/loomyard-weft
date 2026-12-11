verdict: fixed

## Parent changes

## Fixes

- 9a4aaffe9 fixes TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet: `internal/reedengine/lifecycle.go` had grown to 1288 lines, past its ratchet entry of 1278. `Resume`, `ResumeResult`, `planResumeLaunches`, `pairPaused`, `dropStrands`, `allPathsExist` and `pathExists` move unchanged into the new `internal/reedengine/resume.go`. That leaves `lifecycle.go` at 1073 lines, and the ratchet entry is lowered to 1073. The package builds and vets, and the test passes in tier 2.
