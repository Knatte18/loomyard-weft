verdict: fixed

## Parent changes

## Fixes

- `9a079f230` Keep render.go within its file-length ratchet: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/boardengine/render.go` had 1118 lines against its ratchet entry of 1110.
  `entryCell` now adds the `parked` code span and the park bullet in one branch, spells the tag inline in place of the `parkedTag` constant, and drops the redundant "A parked draft shows both" doc line, so the file is back at 1110 lines with the same rendered output.
  The file-length test and the `internal/boardengine` tests pass.
