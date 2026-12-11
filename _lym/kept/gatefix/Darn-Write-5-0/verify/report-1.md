The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/orch-exit-resumes/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/orchcli.TestWatch/reports_already_running_when_the_lock_is_held:
internal/orchcli/watch_test.go:104: watch = exit 1, map[error:resolve main worktree: list git worktrees in "/tmp/lym-1000/rhik0/TestWatchreports_already_running_when_the_lock_is_held936818564/002/prime": dotgit: not a git repository: no .git above /tmp/lym-1000/rhik0/TestWatchreports_already_run...
internal/orchcli/watch_test.go:107: watch = map[error:resolve main worktree: list git worktrees in "/tmp/lym-1000/rhik0/TestWatchreports_already_running_when_the_lock_is_held936818564/002/prime": dotgit: not a git repository: no .git above /tmp/lym-1000/rhik0/TestWatchreports_already_running_whe...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
