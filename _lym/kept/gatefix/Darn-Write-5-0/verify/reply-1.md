Fixed all three comment-format failures from the report, in one commit (`fix: break catch-up comments at sentence boundaries`):

- `internal/dobbyengine/catchup.go:73`: split the wrapped sentence into two sentences, one per line.
- `internal/dobbyengine/doc.go:504`: split the over-long `CatchUpReport` bullet into two lines.
- `internal/dobbyengine/doc.go:505`: split the over-long notice bullet into two lines.

`lym gate test --gate darn-write` now passes: tier1 2539 passed, guard tier0 168 passed, none failed.
Nothing left unfixed. The worktree is clean.
