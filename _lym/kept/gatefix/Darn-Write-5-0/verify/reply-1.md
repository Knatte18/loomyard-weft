## Fixed

- `TestCLIForm_EveryCommand`: `lym board upsert`'s `Long` was over the byte cap.
  The `owner_machine` and `beam` lines moved out of the help text into the `internal/boardcli` package doc.
  The `Use` line still names both keys.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, caused by that edit:
  lowered the ratchet entry for `internal/boardcli/cli.go` to the file's new line count.

Committed as `fix: keep the board upsert help within the Long byte cap`.
`lym gate test --gate darn-write` passes, and the worktree is clean.

## Left

Nothing.
