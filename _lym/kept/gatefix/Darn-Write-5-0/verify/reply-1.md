Both failures are fixed and committed. `lym gate test --gate darn-write` over `internal/loomcli` and `internal/websterengine` passes.

- `TestLintCommentsCmd_OverARepository`: the verb now reads `Env.CommentLintExtensions`, which the test's `Env` left nil, so it panicked. The test now sets it to `.go`.
- `TestRun_VerifyGate/a_failure_then_a_pass_ends_done`: the module path is now read only on a hub whose language row narrows by Go packages, and the test's gate config used the `none` row. It now uses the `go` row.

I left nothing unfixed and found no other failures.
