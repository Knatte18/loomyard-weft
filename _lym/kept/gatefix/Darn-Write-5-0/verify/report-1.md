The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/gitexec-hardening/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gitrepo.TestCherryPick/a_pick_whose_commit_step_fails_returns_git's_error_with_the_pick_in_progress:
internal/gitrepo/replay_integration_test.go:311: CherryPick("e02e4224ed2f6a776ae988596c015a1751ec3a85") with a failing hook error = <nil>; want a wrapped *gitexec.GitError

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
