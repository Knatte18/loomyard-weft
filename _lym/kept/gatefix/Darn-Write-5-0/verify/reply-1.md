Fixed all three comment-format findings; none left.

- `internal/gatecli/doc.go:4`: split the over-long line into two sentences.
- `internal/gatecli/report.go:2`: split the wrapped sentence into two, one per line.
- `internal/reportengine/fixers.go:2`: split the wrapped sentence into two, one per line.

`lym gate test --gate darn-write` passes after the fix, and the worktree is clean.
