Fixed all five comment-format failures by splitting each wrapped sentence at a sentence or clause boundary, and keeping each line under 120 characters:

- `internal/shedadapters/multillm.go`: the `mapOutcome` doc and the `diedError` doc.
- `internal/shedtransient/doc.go`: the list of error-read failures.
- `internal/shuttleengine/doc.go`: the `Result.DeathCause` paragraph.
- `internal/shuttleengine/run.go`: the `APIError` field comment.

The fix is commit `fix: break wrapped and over-long comment lines at sentence boundaries`.
`lym gate test --gate darn-write` now passes: tier1 3230 passed, 0 failed, and the tier0 guard 161 passed, 0 failed.
Nothing is left unfixed, and the worktree is clean.
