verdict: fixed

## Parent changes

## Fixes

- `4924d8372` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/configcli/configcli.go` was 1001 lines, one past the 1000-line cap; the two-line `parseSetFlags` comment on the quoted empty value is now one line, leaving the file at 1000.
- `4f431e52d` fixes `TestCLIForm_EveryCommand`: the `lym config` Long was 2022 bytes against the 2000-byte cap; rewording ("configuration" to "config", "Use --set ... to write config values" to "--set ... writes values", dropping "each") brings it under the cap and keeps every fact, including the empty-string line. `lym gate test --tier 2 ./cmd/lym ./internal/configcli` passes, 708 of 708.
