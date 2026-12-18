Fixed `TestCLIForm_EveryCommand`: the `lym board upsert` help text was over the 2000-byte cap.
I shortened the `notice`/`warning` sentence and the `touches` and `recur` lines in `internal/boardcli/cli.go`;
the package doc already carries the detail.
Commit `8c4edcdfb`.

`lym gate test ./cmd/lym ./internal/boardcli` and `lym gate test --gate darn-write` report no failures.

No failure was left.
