# Share language caches between the test farms of one gatecli test binary

The farm servers that one `internal/gatecli` test binary starts each had a RAM root of their own, so every own-farm test build started with cold Go build, Go module and NuGet caches.
They now share one directory per language's caches, made once per binary the way the shared toolchain parent already is, and later servers reuse the builds, modules and packages earlier servers' runs left.
Production already shares `GOCACHE` and `GOMODCACHE` in the farm's RAM root, and the per-call kept build stays per tree, so production behaviour is unchanged.

## What changes

- `farmwire` gains the serve flag `-test-caches <dir>`, beside `-test-toolchains`.
  It takes effect only with `-test-root`, and `cmd/lymfarm` passes it to `farmserve.Options.SharedCaches`.
- In the non-root mode, `farmserve` replaces each language's cache directory in the RAM root with a link to its namesake in the shared directory, creating the target when missing.
  A link that fails is warned about.
  A failure at the directory's creation or removal leaves that cache in the root; one at the link's creation leaves the root without it.
- The documentation states that the root's trim does not follow those links, so no server removes a cache file another server's run may read.
  No test or code in this change checks that; it rests on the existing trim.
- The `internal/gatecli` farm integration tests start every non-root server with `sharedFarmFlags`, which also hands out the shared toolchain parent.
  A rig can set `ownCaches` to keep its caches unshared.
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` sets it, since it reads which packages the farm lacks, and packages another server left in a shared cache would hide that.
- `tmuxkit.Main` now gives every directory in the run directory owner write permission before removing it.
  The shared caches hold extracted Go modules, which are read-only and would otherwise bar the removal.

## Design decisions

- The shared directories are test-only.
  `Options.SharedCaches` is read only in the non-root mode, and production servers never set it.
- Links in the RAM root, rather than a per-language setting, keep the cache paths the runners already use unchanged.

## To check by hand

- No before and after timing of a farm tier run was taken, so this change makes no speed claim.
  Run `lym gate test --tier 2 --host farm ./internal/gatecli` on the base and on this branch, and compare the own-farm tests' times.
  If either run falls back off the farm, compare the hosts as well.
- Check that the trim leaves linked caches alone, as the documentation says.
- `removeRunDirectory` in `internal/testkit/tmuxkit/tmuxkit.go` is a test-kit change in support of the shared caches.
  Check that it belongs here, and that its permission pass is the right fix for read-only module directories rather than a change to `lymtemp.Remove`.
## Merge danger

The `tmuxkit.Main` change runs after every test binary that uses the kit, so a mistake there reaches every package's test run.
The `farmserve` change reaches only non-root servers that name the new flag.

**Door:** two-way
**Blast radius:** tmuxkit
