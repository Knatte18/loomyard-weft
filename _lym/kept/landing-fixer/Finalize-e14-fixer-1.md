verdict: fixed

## Parent changes

## Fixes

- `2a4b28dde` — `TestCLIForm_EveryCommand` failed because `lym area place-window`'s Use named the optional `--placement` flag as `[--placement <mode>]`, a token the CLI form rejects since Use names required flags only; the Use now drops it, and the flag stays documented in the flag list with its `same` default.
