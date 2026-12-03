# Farm language seam: Go and .NET as implementations, shaped for Python later

`farm-language-seam` · Task · feature, farm, dotnet · draft

Depends on: [`farm-over-private-net`](design-farm-over-private-net.md)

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
