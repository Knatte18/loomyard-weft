verdict: fixed

## Parent changes

## Fixes

- `129da6be4` — `TestCLIForm_EveryCommand` failed on `lym claude run`, whose Use `run [<n>] [-- <claude arguments>]` broke the CLI form; the Use is now `run [<n>] [<claude-arg>...]`, with `TestCommand`'s pin in `internal/claudecli/cli_test.go` updated to match. `TestCLIForm_EveryCommand` (tier 2, `./cmd/lym`) and `./internal/claudecli` pass.
