Fixed both reported wrapped comments by rewriting them as one sentence per line; commit `b30dad4d1`.

- `internal/loomcli/pawlwiring.go`: the doc comment of `dropForkedAccounts`.
- `internal/loomcli/pawlwiring_integration_test.go`: the doc comment of `TestPawlDeps_MarkBeamDropsTheAccountsTheBeamForkedWith`.

`lym gate test --gate darn-write` then ran with exit 0 and no failed tests. No failure was left.
