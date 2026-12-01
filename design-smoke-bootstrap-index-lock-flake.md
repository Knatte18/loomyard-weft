# A loomcli smoke test failed once on a git index.lock left in its rig

`smoke-bootstrap-index-lock-flake` · Note · bug, testkit

## Seen

On 2026-11-30, a tier 2 gate run in the `githubclient-flaky-test` darn run failed once in `internal/loomcli`:
`TestSmokeBootstrapLifecycle/malformed_status_proceeds_to_the_success_envelope_and_logs_why` (`smoke_test.go:780`).
The rig's records commit failed on `index.lock`: `File exists`.
The branch changed only `internal/githubclient/githubclient_test.go`, and the test passed when run alone.

Since `4fe2c185e` (`split-loomcli-tests`), `TestSmokeBootstrapLifecycle` calls `t.Parallel` and runs beside the package's other tests.
It copies a hub of its own, and its subtests still run in sequence.
The failure above is from before that change.

## Idea

Find what else writes the rig's records repository while the subtest commits, such as a background process left from an earlier subtest or a parallel subtest on the same directory.
Make the test wait for it or give each subtest its own repository.


## From issue #324

Imported from [issue #324](https://github.com/Knatte18/loomyard/issues/324).

## What happened

`TestSmokeBootstrapLifecycle/malformed_status_proceeds_to_the_success_envelope_and_logs_why` in `internal/loomcli` failed once in a full `lym gate test --gate darn-write` run (tier 2).
The test passed when run alone.
The branch under test did not touch `internal/loomcli`.

```
smoke_test.go:780: commit malformed status: gitrepo: git commit: git commit -m "smoke: malformed status file for driver-failure rig" -- _lym/shed/loom-smoke-task/status.json: exit 128: fatal: Unable to create '<test tmpdir>/warp-bare-weft/.git/worktrees/loom-smoke-task-weft/index.lock': File exists.
--- FAIL: TestSmokeBootstrapLifecycle/malformed_status_proceeds_to_the_success_envelope_and_logs_why (0.04s)
```

## Why it is abnormal

A gate failure unrelated to the change under test costs a fixer session time and leaves the gate red.
The rig's records worktree had a second holder of `index.lock` while the test committed to it.

## What to do

Find the other holder.
It was not identified in this run.
An unconfirmed guess is a process left over from an earlier subtest, such as its driver, still running git in the same records worktree.
Then either wait for that process to exit before the rig commits, or have the commit path retry on `index.lock`.

Provenance: task `githubclient-flaky-test`, note `gate-fixer-darn-write.md`.
