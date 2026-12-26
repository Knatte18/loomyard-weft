Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
the ratchet entry for `internal/boardcli/cli.go` in `cmd/lym/filelength_test.go` is lowered from 1416 to 1415, the file's line count.
The commit is `fix: lower the file-length ratchet entry for the board CLI to its new line count`.
It records no `Loosened-Check`, since the lower limit is tighter.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and the file-length test run on its own all pass.
Nothing is left unfixed, and the worktree is clean.
