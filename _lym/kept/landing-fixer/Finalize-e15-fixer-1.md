verdict: fixed

## Parent changes

## Fixes

- 3e1c996a9 fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/boardcli/cli.go` was 1602 lines against its ratchet of 1599, after the `lym board profiles` help text gained three lines for the darn-only profiles. The help text is folded back to 1599 lines. It still names `driver` and what it is for: trials, walks and test drives against a real hub. The writer-model detail is dropped from the help text; the shipped profile template and the docs still carry it. The test passes under `lym gate test --tier 2`.
