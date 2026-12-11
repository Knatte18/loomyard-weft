# Gate fix reply

## Fixed

- `internal/orchcli.TestWatch/reports_already_running_when_the_lock_is_held`:
  `watchCmd` in `internal/orchcli/watch.go` read the beam slug at startup, which lists git worktrees,
  so a watcher that should report `already_running` failed on the test's stand-in `.git` directory.
  The slug is now read inside the exit relaunch.
  No test changed.

## Left

None.

`lym gate test --gate darn-write` and `lym loom lint-comments` pass, and the worktree is clean.
