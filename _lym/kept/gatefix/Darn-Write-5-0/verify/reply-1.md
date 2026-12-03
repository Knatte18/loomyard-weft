Fixed all three comment-wrap failures, in one commit (`fix: break wrapped comments in landing batch files at sentence boundaries`):

- `internal/landingshed/finalize_batch.go`: the `memberStands` doc comment is now two sentences, one per line.
- `internal/landingshed/finalize_batch.go`: the `chainBisection` doc comment is now one sentence per line.
- `internal/landingshed/finalize_batch_test.go`: the file header is now two sentences, one per line.

`lym gate test --gate darn-write` passed: tier1 ran 1087 tests with 0 failures, and the tier0 guard tests ran 166 with 0 failures.
The worktree is clean.
Nothing was left unfixed.
