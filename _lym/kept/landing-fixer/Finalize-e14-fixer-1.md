verdict: fixed

## Parent changes

## Fixes

- `5e5d0c2b8` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/loomcli/decision.go` had grown to 2160 lines, past its ratchet entry of 2156.
  `decisionReplaceVerb` now builds its result through `noticeOutcome`, which sets `notice_held_back` and `record_store_error` the same way the inline code did, so the file is 2154 lines.
  The file's ratchet entry in `cmd/lym/filelength_test.go` is lowered to 2154, as the test requires.
  Tier 2 for `./cmd/lym` and `./internal/loomcli` passes: 2826 tests, 0 failures.
