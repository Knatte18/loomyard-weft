# Let a gate tier keep its go test result cache

Every tier command runs with `-count=1` first in its GOFLAGS, so `go test` neither reads nor writes its test result cache.
Each run links and runs every package in its scope again, even one whose code and inputs did not change.
The cache was turned off because the logs of hub-building tests grew it to about 750 GB.
tier0 tests build few hubs, so their logs are expected to stay small; that growth has not been measured.

## What changes

- A tier may set `gate.tiers.<tier>.test_cache: true`, default false.
  `go test` then reuses a package's result while its test binary, flags, and the files and environment variables
  its tests read are unchanged, and skips linking that binary.
- Merging this turns the cache on nowhere: a tier without the key keeps `-count=1`.
  Giving tier0 its cache back takes setting the key in the hub's config.
- A run that must start its tests keeps `-count=1` even on a caching tier:
  a tier with `carry: false` or `manual: true`, the billed tier, a `--no-carry` or `--copies` call, guard steps included,
  and a call of a gate key with `reuse: false`.
- A card's verify line and a drift step run with a GOFLAGS that opens with `-count=1`.
  A caching tier whose `env` sets no GOFLAGS drops every `-count=1` that opens the inherited value,
  so a gate call from there caches too.
  A `-count` anywhere else in GOFLAGS, in the tier env's own GOFLAGS, or in the words after `--` still wins.
- The config load refuses `test_cache: true` on a tier whose counter is not `go-json`.

## Design decisions

- A caching tier's GOFLAGS opens with `-skip=^tier<N>$` (`gateslot.TierCacheKeyFlag`).
  The tiers share one test binary per package, and an environment variable picks the tier.
  Go stores the list of files and variables a cached result read under the binary and its arguments alone,
  so two tiers with the same arguments overwrite each other's list and miss after the other's run.
  The flag skips no test, since no Go test, benchmark, fuzz test or example can be named `tier<N>`,
  and `-test.skip` is among the flags `go test` allows on a cached run.
- The gate adds that argument itself rather than leaving it to each hub's tier command,
  so turning the cache on for a second tier cannot bring the overwrite back.
- The flag sits first in GOFLAGS, so a `-skip` of the hub's own or in the words after `--` replaces it.
- The green-run fingerprint leaves `test_cache` out: a pass is the same pass whether or not `go test` replayed a result.

## Tests

- `TestLoadConfig` loads `test_cache: true` on a go-json tier and refuses it on a vstest tier.
- `TestLeaseEnv` covers `TierEnv`: which flag each kind of tier gets, and which opening `-count` a caching tier drops.
- A `TestGateTest_Scenario` subtest checks the GOFLAGS a stand-in tier command receives from `lym gate test`,
  cached and in the live cases.

## To check by hand

- No test here runs a real `go test` twice through a caching tier.
  Set `test_cache: true` on tier0, run it twice over an unchanged package, and look for `(cached)`;
  then run another caching tier and tier0 again, and check that tier0 still hits.
- Measure the build cache's growth over some days with tier0 caching before keeping the key.
- From a card's verify line or a drift step, run a gate call on a caching tier whose `env` sets no GOFLAGS,
  and check that the inherited `-count=1` does not stop it caching (`gateslot.TierEnv`, `internal/gateslot/pool.go`).
- A known limit: for such a tier, a `-count=1` that a session itself exports at the start of its GOFLAGS is dropped too.
  One after another flag is kept.

## Merge danger

**Door:** two-way
**Blast radius:** gate
