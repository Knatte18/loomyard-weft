Fixed, in commit `eaaaadb90`:

- `TestKeyNames_StringLiteralsNameEveryConfigKeyWithItsModule` (`internal/gateslot/tierchecks.go:51`):
  the refusal for two build steps that share a command and dir now names `timeout_min` by its full key,
  as in "but env or gate.build.timeout_min differs".
  The row in `internal/gateslot/config_test.go` that asserts the exact message follows the new wording and is no looser.

Left: none.
`lym gate test --gate darn-write` passed after the commit.
