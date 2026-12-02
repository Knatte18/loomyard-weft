verdict: fixed

## Parent changes

## Fixes

- e72d85dc4 — fixes `TestCLIForm_EveryCommand`: the `lym board list` Long was 2309 bytes, over the 2000-byte cap. It drops the account column's detail, which the `boardcli` package doc already states, condenses the project and queue lines, and moves the release queue's meaning into the package doc. The `cmd/lym` and `internal/boardcli` tier2 tests pass: 765 of 765.
