verdict: fixed

## Parent changes

## Fixes

- 5e9bb7a09 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/shedadapters/bouncer.go` held 2415 lines, past its ratchet entry of 2412. The commit trims three doc-comment lines the task's Bouncer-hook split added, so the file is at 2412 again and no meaning is lost: `SpentBudgetEscalates` drops a sentence that repeated what `BlockingEscalates` set means; `escalateRecording` names the hard-cap and operator-alone marks in one line and folds the re-call's read of the operator-alone mark into the line on reusing an existing record. No test or ratchet entry changed. The file-length tests pass in tier2.
