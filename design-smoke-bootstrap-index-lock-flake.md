# A loomcli smoke test failed once on a git index.lock left in its rig

`smoke-bootstrap-index-lock-flake` · Note · bug, testkit

## Seen

On 2026-11-30, a tier 2 gate run in the `githubclient-flaky-test` darn run failed once in `internal/loomcli`:
`TestSmokeBootstrapLifecycle/malformed_status_proceeds_to_the_success_envelope_and_logs_why` (`smoke_test.go:780`).
The rig's records commit failed on `index.lock`: `File exists`.
The branch changed only `internal/githubclient/githubclient_test.go`, and the test passed when run alone.

## Idea

Find what else writes the rig's records repository while the subtest commits, such as a background process left from an earlier subtest or a parallel subtest on the same directory.
Make the test wait for it or give each subtest its own repository.
