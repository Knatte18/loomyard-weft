verdict: fixed

## Parent changes

## Fixes

- 01238d0d2 fixes `TestCLIForm_EveryCommand`: the `lym board promote` and `lym board upsert` help pages ran past the 2000-byte cap (2097 and 2118 bytes). The steps warning sentence in the help of `promote`, `upsert`, `upsert-batch` and `merge` is now short, and the package doc of `internal/boardcli` names the steps and who takes them. `promote` merges two sentences to make room, and `upsert` drops its `front`/`on_land`/`discussed` field line, which the package doc already covers.
- 90d375d36 fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/boardcli/cli.go` was at 1559 lines, over its 1550 ratchet entry. The notice and warning envelope code of the four task writes is now one helper, `outputOkWithNoticeAndWarning`, which brings the file to 1533 lines, and the ratchet entry drops to 1533. `lym gate test --tier 2 ./cmd/lym ./internal/boardcli` passes: 826 passed, 0 failed.
