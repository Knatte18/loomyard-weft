## Fixed

- `TestCLIForm_EveryCommand`: the `lym creel post` help text was over the 2000-byte cap.
  `internal/creelcli/cli.go` now states the reply rule more briefly and drops the `--expect-reply` paragraph.
  The flag's own help line and the `internal/creelcli` package doc already cover that flag.

## Left

- Nothing.

`darn-guards`, `darn-write` and the comment lint pass on the committed tree, and the worktree is clean.
