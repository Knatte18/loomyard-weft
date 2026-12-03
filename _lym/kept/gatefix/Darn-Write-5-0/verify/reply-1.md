Fixed all four reported comment failures, in `internal/beamcli/dobbyintake_realgithub_test.go` and `internal/hubissues/hubissues_realgithub_test.go`.
Each wrapped or over-long comment now runs one sentence per line.
No test or assertion changed.
`lym gate test --gate darn-write` passes: tier1 with 367 passed and 2 skipped, and the guard tier0 with 169 passed.
Committed as `fix: break the real-GitHub test comments at sentence boundaries`; the worktree is clean.
Nothing left unfixed.
