## Goal

```markdown
## Seen (2026-12-02)

The farm runs Go tiers only.
The transport is language-neutral: the connection, slot leases, the sandbox with its namespaces and seccomp, the binary update, the tree stream and the result relay.
Four parts are Go-only:

- `internal/farmserve/provision.go` fetches the Go version a hub names;
- the caches `GOCACHE` and `GOMODCACHE`, and the trim that clears them;
- the module source, read from `go.sum` (`internal/farmlisten`, `internal/farmwire`);
- `internal/farmserve/runner.go`, which finds the `go` binary and builds the run environment.

The OSL46 hubs are .NET repositories with NuGet packages, so they cannot use a farm today.

## Idea

- One language seam in the farm, with Go and .NET as its first implementations, each owning those four parts.
- .NET: provision the .NET SDK version a hub names, keep a NuGet cache on the farm,
  and send the packages `packages.lock.json` or `obj/project.assets.json` names that the farm lacks.
- The hub sends packages from its own machine's cache, never the farm fetching from a feed:
  a private feed then needs no credentials on the farm.
- A test that only runs on Windows cannot run in WSL2; the tier config marks it to run locally.
- Shape the seam so Python fits later without a redesign:
  an interpreter version to provision, a package cache, a lock file naming the packages, and a test command.
- One darn with profile `solid` should hold it, unless Discussion finds the seam larger.
- A .NET build takes much longer than a Go build, and it has no shared build cache like `GOCACHE`:
  its incremental build lives in each project's `obj/` and `bin/`, which a fresh tree per run throws away.
  So the farm keeps one working tree per hub with its `obj/` and `bin/`, and each run brings it up to the run's tree,
  through the delta send in `farm-over-private-net`, so `dotnet build` only rebuilds what changed.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Warm .NET working tree split off

Decision: The farm keeping one working tree per hub with obj/ and bin/ for incremental dotnet builds is out of this run's scope; it is filed as the note farm-dotnet-warm-tree. The run holds the farmwire protocol bump, the language seam in farmserve and farmlisten with Go behind it unchanged, .NET provision, NuGet cache and run env, and the per-tier gate.tiers.<tier>.farm: false marker.

Rationale: The warm tree is a performance step independent of correctness, and it touches the run-directory lifecycle and tree store, the riskiest farm code.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - robustness-fixes-outside-board-entry (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
