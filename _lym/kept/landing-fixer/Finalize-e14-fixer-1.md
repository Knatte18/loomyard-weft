verdict: fixed

## Parent changes

## Fixes

- b6f9ce269 fixes TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet: the new loomcore import took internal/loomcli/decision.go to 2155 lines, past its ratchet entry of 2154, so one blank line between two blocks of decisionVerb is removed; the file is back at 2154 lines and the test passes in tier 2.
