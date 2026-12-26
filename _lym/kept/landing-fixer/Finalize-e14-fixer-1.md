verdict: fixed

## Parent changes

## Fixes

- `afe79f6a0` — `TestCLIForm_EveryCommand` failed because the help text of `lym fabric pull` was 2035 bytes against a cap of 2000. The commit drops an aside in `internal/fabriccli/weft_verbs.go` that only restated that the pull aborts; no test changed. `lym gate test --tier tier2 ./cmd/lym ./internal/fabriccli` passes: 707 passed, 0 failed, 0 skipped.
