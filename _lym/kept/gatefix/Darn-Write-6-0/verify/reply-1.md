Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
`internal/boardcli/cli.go` was one line past its ratchet entry.
I removed the comment line on `hubRepo` that restated the `config.IntakeTrustedLogins...` argument below it, and committed the change.

After the fix, `lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` all passed.
No failure is left.
