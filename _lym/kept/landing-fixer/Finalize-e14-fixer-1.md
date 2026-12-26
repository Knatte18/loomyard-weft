verdict: fixed

## Parent changes

## Fixes

- `d3c5b98bd` — brings the help text of `lym board intake import` back under the 2000-byte cap that `TestCLIForm_EveryCommand` holds; it was 2297 bytes. The vetting paragraph is shorter, and the result keys `empty_body` and `local_paths` moved to the package doc in `internal/boardcli/doc.go`. No test changed. The tier 2 run of `./cmd/lym` and `./internal/boardcli` passed all 923 tests.
