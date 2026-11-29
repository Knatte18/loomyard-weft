# Agent sessions build Go with -trimpath to share the build cache

This change is configuration only and leaves the repository's code unchanged.
The shared `env.yaml` now sets `env.vars.GOFLAGS` to `-trimpath`.
Every process started for this repository's checkouts exports that value, agent sessions included.

## Why

A sample of recent Go build cache entries found about 9% of their bytes holding a checkout's absolute path.
They came from agent sessions' own `go build` and `go vet` compile checks, which built without `-trimpath`.
Each checkout wrote its own copy of those entries, which no other checkout could reuse.
Test runs already build with `-trimpath`.
With the same flag, a compile check reuses entries from test runs and from other checkouts' checks of the same source.

## Design decisions

- The value goes in the env module's shared file, not in code.
  The code names no language, and the env module's template stays language-neutral,
  so a Go-only default belongs in this repository's own configuration.
- Nothing relies on an absolute `runtime.Caller` path in an untrimmed build.
  The only production caller, `RepoRoot` in `tools/internal/devbin`, takes the root from `go.mod` at or above the working directory when the recorded path is relative.
  `go run ./tools/deploy` and `tools/sandbox` both start inside the module, so they resolve the same root.
- Test runs are unaffected.
  The test environment's GOFLAGS merge keeps an inherited value and appends its own `-trimpath`, and Go takes the last occurrence of a repeated flag.

## Merge danger

**Door:** two-way
**Blast radius:** builds
