verdict: fixed

## Parent changes

## Fixes

- 4bc314f46: fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which failed because the task's login watch put `internal/shuttleengine/run.go` at 1908 lines against its ratchet entry of 1906 and `internal/shuttleengine/wait.go` at 2209 against 2206. The login watch moves from its own `Run` field into `apiErrorWatch`, the watch that drives the restart after a failed login. `Wait` seeds it from the record in the existing `apiErrorWatch` literal, and `reseedAfterRelaunch` carries it over a relaunch. Both files are now at their ratchet entries. The ratchet test passes, and so does the whole `internal/shuttleengine` package in tier 2 (1685 passed, 0 failed). No check was loosened.
