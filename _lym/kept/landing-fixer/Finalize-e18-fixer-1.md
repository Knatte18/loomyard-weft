verdict: fixed

## Parent changes

## Fixes

- `3d0f3663a` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: the task's catch-up and detach seam defaults move out of `wire.go` into `wireCatchUpSeams` in `catchup.go`, and the continue-pass refusal plus detach notice become `admitContinuePass` in `catchup.go`; `arm.go` is back at its ratchet entry of 1223 lines, `wire.go` drops to 1785 lines and its ratchet entry is lowered from 1790 to 1785, with no behaviour change (the file-length guard passes in tier 2, and the battencli continue-pass, catch-up, detach and wire tests pass in tier 0).
