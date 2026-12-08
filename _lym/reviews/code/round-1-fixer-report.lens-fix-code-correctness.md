```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed (fix-code-correctness lens).

no findings

- `LoadConfig` with `substrate: null`: `checkValues` passes because the pointer is nil, and `cfg.Substrate` is "". The new branch sets key "substrate" and calls `substrateRefusal("")`. `Route` then gives the way forward, and the existing route-error path covers a failure of `Route`. If the document does not parse, `yaml.Unmarshal` into cfg fails first, as it did before the change. If `checkValues` fails, its error is kept, because the new branch runs only when err is nil. `key, err :=` reuses the outer err and declares key, and it compiled. The red-check showed `TestLoadConfig/SubstrateNull` failing with the branch disabled.
- `CheckCampaign` routes the harness refusal by "substrate". The message text is unchanged. The test row moved to `ROUTE(substrate)` and failed with the old key in place.
- `envkit.hardenCampaign` now carries `Substrate: SubstrateLymHub`. The other Config literals without a substrate don't reach `substrateBrief`, whose one production caller is `SeedBrief`, called from `shedadapters/bouncer.go:2153`:
  - `loomcli/hardenwiring.go:407` falls back to the template, which sets lym-hub, and reads only `MaxBounces`.
  - The hardenwiring tests exercise `Entry` and the value checks, not the seed.
- The trimmed tests still fail when the harness brief renders the lym-hub brief. `TestHardenRoundKey`'s non-lym subtest failed on the command and on "lym harden", ".dev-bin" and "lym fabric". `TestCampaignSeedBrief/AHarnessSubstrateNamesItsCommand` failed on its wantSubs.

Throwaway repositories created: none.

Tool calls:
- A grep for hardenshed Config literals and the callers of `SeedBrief` and `substrateBrief`: my context did not show which callers build a Config without a substrate.
- `internal/loomcli/hardenwiring.go:395-415`: my context did not show whether that `Config{}` fallback reaches the seed.
