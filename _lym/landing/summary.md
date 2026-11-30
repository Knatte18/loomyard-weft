# Let a gate tier keep its go test result cache

Every tier command runs with `-count=1` first in its GOFLAGS, so `go test` neither reads nor writes its test result cache.
Each run therefore links and runs every package in its scope again, even one whose code and inputs did not change.
The cache was turned off because the logs of hub-building tests grew it to hundreds of gigabytes;
unit tests build few hubs, so their logs stay small, and the fast tier can afford to keep it.

## What changes

- A tier may set `gate.tiers.<tier>.test_cache: true`.
  Its command then runs without `-count=1`, so `go test` reuses the result of a package whose test binary, flags,
  and read files and environment are unchanged, and skips linking that binary.
  Every tier without the key keeps `-count=1`, so nothing changes for a hub until it sets the key.
- A caching tier's GOFLAGS opens with `-skip=^tier<N>$` instead (`gateslot.TierCacheKeyFlag`).
  The tiers share one test binary per package and the tier is picked by an environment variable.
  Go stores the list of files and variables a cached result read under the binary and its arguments alone,
  so two tiers with the same arguments overwrite each other's list and each lookup after the other tier's run misses.
  The flag gives each tier its own arguments.
  It skips only a top-level test named `tier<N>`, which no Go test, benchmark, fuzz test or example can be named, so it skips nothing;
  `-test.skip` is among the flags `go test` allows in a cached run.
- The config load refuses `test_cache` on a tier whose counter is not `go-json`, since only `go test` keeps that cache.
- `gateslot.TierEnv` builds a tier run's environment; `WithTestCacheOff` keeps serving the non-tier slot holders.

## Design decisions

- The distinct argument is added by the gate rather than left to each hub's tier command,
  so a hub that turns the cache on for a second tier cannot reintroduce the overwrite by forgetting it.
  Only caching tiers get it: a tier under `-count=1` writes no cache entry, so it has none to collide.
- The flag sits first in GOFLAGS, so a `-skip` of the hub's own or in the words after `--` still wins.
- The green-run fingerprint leaves `test_cache` out: a pass is the same pass whether or not `go test` replayed a result.
- Turning the key on for tier0, and measuring the build cache's growth over some days before keeping it,
  are configuration and operation after this lands, not code in this change.
  The one-day trim of the build cache by `lym cleanup` stays as it is.

## Tests

- `TestLoadConfig` gains a row that loads `test_cache: true` on a go-json tier and one that refuses it on a vstest tier.
- `TestLeaseEnv` gains `TierEnv` rows: a tier without the key gets `-count=1`, tier0 and tier2 with it get their own `-skip` flags.

## Merge danger

**Door:** two-way
**Blast radius:** gate
