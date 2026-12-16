# Gate fix reply

The listed failure is fixed.
`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments --base 9ef51765f` pass, and the worktree is clean.

- `TestCLIForm_EveryCommand` (`cmd/lym`): the `Use` line of `lym peer keep-off` was `keep-off <row>|all`, which the CLI form does not allow.
  It is now `keep-off <row>` (`internal/peercli/cli.go`).
  The command accepts the same arguments, `all` included, and its long help still says that `all` covers every row and shows `lym peer keep-off all` as the example.

No failures were left, and no test was changed.
