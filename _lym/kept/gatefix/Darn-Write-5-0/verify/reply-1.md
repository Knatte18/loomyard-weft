# Fixed

`cmd/lym.TestCLIForm_EveryCommand`, both over-long `Long` texts:

- `lym board list`: moved the `--text` root-row detail from `--help` into the `internal/boardcli` package doc.
- `lym board intake import`: tightened two sentences with the same meaning.

My `list` edit left `internal/boardcli/cli.go` two lines under its file-length ratchet,
so I lowered that entry in `cmd/lym/filelength_test.go` from 1444 to 1442.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` pass, and the fixes are committed.

# Left

Nothing.
