```yaml
lens: code-tests
outcome: reported
```

Task: own the code-tests lens, mapping each behaviour the diff adds or changes to the test that would fail if it broke.

**Per-behaviour list**

| Behaviour the diff adds or changes | Test that pins it |
|---|---|
| `tierFile.TestCache` decodes `test_cache: true` into `Tier.TestCache` on a go-json tier | `TestLoadConfig` row "test_cache true loads on a go-json tier" (`internal/gateslot/config_test.go:379-384`) |
| Config load refuses `test_cache` on a non-go-json counter, with its way forward | `TestLoadConfig` row "test_cache on a vstest tier" (`internal/gateslot/config_test.go:385`) |
| `TierCacheKeyFlag(number)` renders `-skip=^tier&lt;N&gt;$` | `TestLeaseEnv` `TierEnv` rows with literal `-skip=^tier0$` and `-skip=^tier2$` (`internal/gateslot/pool_test.go:603-604`) |
| `TierEnv` picks `-count=1` without TestCache and the tier's own flag with it, keeps the rest of GOFLAGS and leaves its base unchanged | `TestLeaseEnv` `TierEnv` rows (`internal/gateslot/pool_test.go:601-616`) |
| `WithTestCacheOff`, refactored onto `withLeadingGoFlag` | existing `TestLeaseEnv` `WithTestCacheOff` rows (`internal/gateslot/pool_test.go:584-590`) |
| `runTierCommands` builds the command env through `TierEnv`; a tier without `test_cache` still gets `-count=1` first | integration assertions `record.GoFlags != "-count=1 -trimpath -p=3"` (`internal/gatecli/test_integration_test.go:1262`, `:2179`, `:2206`) |
| `runTierCommands` passes `run.number` and `run.tier` so a `test_cache` tier's command gets its own `-skip=^tier&lt;N&gt;$` | **none** |
| A `test_cache` tier's `go test` replays a cached result across runs, and a second caching tier does not overwrite it | **none** |
| Doc and template prose | exempt (static prose) |

**Findings**

1. **MEDIUM**, class `design`, at `internal/gatecli/tierrun.go:235`.
   No test drives a `test_cache: true` tier through `lym gate test` and checks the GOFLAGS its command receives.
   The stand-in records GOFLAGS (`internal/gatecli/test_integration_test.go:305`), but every assertion on it covers only the `-count=1` path (`:1262`, `:2179`, `:2206`).
   Wiring that passed the wrong tier number, or a tier without `TestCache`, would pass every test.
   The fix is a row in the existing stand-in integration test, a hub tier with `test_cache: true` at a number other than 0, asserting `record.GoFlags == "-skip=^tier&lt;N&gt;$ -trimpath -p=3"`.

2. **LOW**, class `design`, at `internal/gateslot/pool.go:498-505`.
   No test shows that `go test` reuses a result under `TierCacheKeyFlag`, or that two tiers with distinct flags keep separate entries.
   That is the behaviour the change exists for (per `docs/research/gate-cpu-study.md`, as the decision record cites it).
   The flag's cacheability rests only on the toolchain's list, where `-test.skip` is cacheable (`$GOROOT/src/cmd/go/internal/test/test.go:1848`), and no test pins it.
   A boundary test would run a real `go test -json` twice on a trivial fixture package with a private `GOCACHE`, under `TierEnv` for two tier numbers, and assert `(cached)` on the second run of each.

Tool calls:
- `grep` of the gatecli tests for count=1, TestCacheOffFlag, GOFLAGS and test_cache: my context lacked any gatecli test asserting a tier command's GOFLAGS.
- `grep` of the gatecli tests for the stand-in's GoFlags assertions: to find which integration rows pin the GOFLAGS that `runTierCommands` produces.
