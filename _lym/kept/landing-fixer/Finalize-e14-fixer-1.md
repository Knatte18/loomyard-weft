verdict: fixed

## Parent changes

## Fixes

- eaf6c01e13bad7481d74c817445a215ed4f8359c — fixed `TestCLIForm_EveryCommand` in `cmd/lym`: the `lym loom decision add` help text was 2150 bytes against the cap of 2000, so its paragraph on tmux-tier and unbilled tier3 runs in `internal/loomcli/decisioncmd.go` is worded shorter, now 1986 bytes. The cap and the test are unchanged; `contracts/specs/loom-run-calls-spec.md` holds the rule at full length. Tier 0 and tier 2 of `./cmd/lym` and `./internal/loomcli` pass.
