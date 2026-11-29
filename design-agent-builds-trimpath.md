# Agent sessions build Go without -trimpath, so their compile checks share no cache

`agent-builds-trimpath` · Task · enhancement, shuttle, gate · starting · Worktree-Create

Depends on: [`gate-disk-retention`](design-gate-disk-retention.md)

### Seen (2026-11-29, gate-disk-retention)

A sample of 300 Go build cache entries of 1–20 MB written in the last 24 hours found 35, about 9% of the sampled bytes, holding a worktree's absolute path.
Gate runs build with `-trimpath`, so these come from builds without it: agent sessions' own `go build` and `go vet` compile checks, one set per worktree, which no other worktree reuses.
The other 91% are trimmed builds of distinct source trees, the normal cost of many worktrees changing code.

### Idea

Export `GOFLAGS=-trimpath` to agent sessions, for example with `lym config env --set vars.GOFLAGS=-trimpath` on a Go hub, so their compile checks share cache entries with gate runs and with each other.
Check first that no agent workflow relies on absolute paths from `runtime.Caller` in a raw build.
