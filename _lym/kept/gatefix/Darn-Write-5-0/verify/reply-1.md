Fixed all four reported comment-format failures in one commit, `fix: break wrapped and over-long comment lines at sentence boundaries`:

- `internal/battencli/inflight.go`: the file header is now two sentences, one per line.
- `internal/battencli/inflight.go`: the over-long `readTacklerAsArbiterMarker` doc line is split into two sentences.
- `internal/battenshed/deps.go`: the `ChildArbiter.Alive` comment is two sentences.
- `internal/sheddriver/agentshuttle.go`: the `RunnerShuttle.Start` comment is two sentences.

`lym gate test --gate darn-write` passed in tier1 and in the guard tier0: 2689 and 166 tests, none failed.

Nothing left unfixed. The worktree is clean.
