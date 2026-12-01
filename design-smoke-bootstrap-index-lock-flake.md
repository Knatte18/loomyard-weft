# A loomcli smoke test failed once on a git index.lock left in its rig

`smoke-bootstrap-index-lock-flake` · Note · bug, testkit

## Seen

`TestSmokeBootstrapLifecycle/malformed_status_proceeds_to_the_success_envelope_and_logs_why` in `internal/loomcli` (`smoke_test.go:780`) failed once on 2026-11-30 in a full `lym gate test --gate darn-write` run, tier 2 (issue #324).
The rig's records commit failed on `index.lock`: `File exists`, under `warp-bare-weft/.git/worktrees/loom-smoke-task-weft/`.
The branch changed only `internal/githubclient/githubclient_test.go`, and the test passed when run alone.
The rig's records worktree had a second holder of `index.lock` while the test committed to it, and the run did not identify it.
The failure cost a gate-fixer session and left the gate red (task `githubclient-flaky-test`, note `gate-fixer-darn-write.md`).

Since `4fe2c185e` (`split-loomcli-tests`), `TestSmokeBootstrapLifecycle` calls `t.Parallel` and runs beside the package's other tests.
It copies a hub of its own, and its subtests still run in sequence.
The failure above is from before that change.

## Idea

Find the other holder of the rig's records repository while the subtest commits.
One unconfirmed guess is a process left over from an earlier subtest, such as its driver, still running git in the same records worktree;
another is a parallel subtest on the same directory.
Then make the test wait for it, give each subtest its own repository, or have the commit path retry on `index.lock`.
