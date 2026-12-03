# Fixing the reed code review, round 1: re-recording the tmux sessions

The record command named in `internal/testkit/tmuxrec/recordings_realtmux_test.go` carries no `--host local`.
Run as written, every scenario failed to save with `no such file or directory` for a directory that exists on this machine;
the run's temp paths suggest it went to the farm, where the worktree path is absent.
With `--host local` added, the same command wrote all the recordings.
Nothing in the failure says the run left the machine.
