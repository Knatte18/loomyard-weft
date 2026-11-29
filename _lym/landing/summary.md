# Agent sessions build Go with -trimpath to share the build cache

This change is configuration only, and the merge carries no file changes.
The hub-wide `env.yaml` now sets `env.vars.GOFLAGS` to `-trimpath`.
That file is committed outside this branch and the value is already in effect.
`lym` exports it to every process it starts for the hub, agent sessions included.

## Why

A sample of recent Go build cache entries of 1–20 MB found about 9% of the sampled bytes holding a checkout's absolute path.
Test runs already build with `-trimpath`,
so these came from agent sessions' own `go build` and `go vet` compile checks, which did not.
Each checkout wrote its own copy of those entries, which no other checkout could reuse.
With the same flag, a compile check can reuse entries from test runs and from other checkouts' checks of the same source.

## Design decisions

- The value is set in the env module's hub file, not in code.
  The env module's template stays language-neutral, so a Go-only variable belongs in this hub's own configuration.
- The flag reaches every `go` command that inherits the variable, not only compile checks.
  A `go run ./tools/deploy` from such a process now builds a trimmed `lym` binary.
- Under `-trimpath`, `runtime.Caller` records module-relative paths.
  Its production use, `RepoRoot` in `tools/internal/devbin`, then takes the root from `go.mod` at or above the working directory.
  `go run ./tools/deploy` and `tools/sandbox` therefore need to start inside the module.
- Test runs keep `-trimpath`.
  A gate tier's own `GOFLAGS` replaces the inherited value,
  and the other builds that hold a gate slot append `-trimpath` themselves.

## To check by hand

- The effect on the build cache was not measured after the change.
  Sampling recent cache entries again would show whether entries holding a checkout's path still appear.

## Merge danger

**Door:** one-way
**Blast radius:** builds

Reverting the landing commit does not remove the variable.
To undo it, run `lym config env --unset vars.GOFLAGS` from the prime.
