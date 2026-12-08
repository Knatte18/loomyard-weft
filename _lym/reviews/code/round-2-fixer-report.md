---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (fixed, commit `f6b345acd`): moved `changedSince` with its doc comment, unchanged, from `internal/driftengine/verify.go` to `internal/driftengine/verifywindow.go`, after `judgeChange`.
  Added `slices` and `strings` to `verifywindow.go`'s imports; `verify.go` still uses every import it had, and `go vet ./internal/driftengine` is clean.
  Extended `verifywindow.go`'s file header with a line saying it words the guard's halt over the changes the session could have made.
  `verify.go` is now 1319 lines, and its `fileLengthRatchet` entry in `cmd/lym/filelength_test.go` is lowered from 1374 to 1319.
  `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes, and so does `lym gate test ./internal/driftengine`.
  The fix adds and changes no test assertion, so there was nothing to red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
