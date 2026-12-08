```yaml
lens: code-correctness
outcome: reported
```

**code-correctness — functions/branches, case run, verdict**

1. `checkValues` substrate branch, `substrate: sandbox` → not in `substrates` → refused with key `substrate`. Correct.
2. `checkValues`, `substrate: ""` → non-nil pointer to `""`, not in list → refused. Correct.
3. `checkValues`, `substrate: null` (or `substrate:` with no value) in any layer → `yamlengine.Merge` lets the upper unit replace the template's `lym-hub`, so the resolved document holds a null; it decodes into `*string` as nil → check skipped; `Config.Substrate` = `""`; `LoadConfig` returns no error. **Wrong** (finding 1).
4. `CheckCampaign`, harness substrate with `Harness=" "` → TrimSpace → `""` → refused first, routed via `reviewbudget.Route("harness")`. When no file layer holds `harness`, the route is the hub-wide `lym config hardener --set harness=<n>` from the prime. Routes, but see finding 2.
5. `CheckCampaign`, `Substrate=""` (reachable via case 3) → harness check doesn't fire; tier-test loop `continue`s for every package (`"" != SubstrateLymHub`) → Preflight passes a broken config silently. Part of finding 1's path.
6. `CheckCampaign`, `live-tier`/`harness` substrate with a package holding no tier test → tier-test check skipped; copies-tier check still applies. Correct as intended.
7. `SeedBrief`, Entry error → `moduleBrief` returns the error before the substrate brief renders. Correct.
8. `SeedBrief`, lym-hub / live-tier / harness with packages → module paragraph + `\n\n` + substrate paragraph. Correct.
9. `substrateBrief`, harness command containing a backtick (e.g. ``a `b` c``) → `%s` inside a single-backtick code span breaks the span in the rendered charter. Cosmetic; not raised.
10. `substrateBrief`, `Substrate=""` → panic. Reachable via cases 3/5 (finding 1).
11. `Config.Harness` set while substrate is `lym-hub` → silently ignored. Harmless; not raised.

**Findings**

1. **MEDIUM — design — PLAUSIBLE (traced, not run)** — `internal/hardenshed/substrate.go:65`
   Summary: a null `hardener.substrate` in any layer passes `checkValues` and `CheckCampaign`, then panics the loom process inside the Bouncer's seed render; the panic's premise ("which LoadConfig refuses") is false.
   Evidence: `internal/yamlengine/layers.go:36-38` (upper unit replaces lower; no layer can delete a key, so null overrides the template); `internal/hardenshed/config.go:387` (check only when pointer non-nil; YAML null → nil); `internal/hardenshed/campaign.go:58,73` (empty substrate skips both new checks); `internal/shedrecipe/entries_bouncer.go:383` + `internal/shedadapters/bouncer.go:2153` (SeedBrief reached in a real run).
   Fix: refuse a null/empty substrate in `checkValues` (e.g. decode it and refuse when the key is present but `""`/null), or check `cfg.Substrate` after `Unmarshal` in `LoadConfig`; alternatively make `substrateBrief`/`SeedBrief` return an error instead of panicking.

2. **LOW — design** — `internal/hardenshed/campaign.go:58-59`
   Summary: the empty-harness refusal routes by the layer holding `harness`; when the operator set `substrate: harness` only in the task's run_settings, `harness` sits in no file layer, so the way forward is a hub-wide `lym config hardener --set harness=<n>` from the prime, which sets the command for every hardener task of the hub instead of the task's run_settings (and the `<n>` placeholder suggests a number).
   Evidence: `internal/reviewbudget/reviewbudget.go:113-123` (default branch for an unheld key), `:115` (`<n>` placeholder).
   Fix: route by the layer that holds `substrate`, or name the task's run_settings write for `harness`.

**Tool calls**
1. Grepped SeedBrief wiring / `reviewbudget.Route` / configengine null handling — context lacked the seed's production call site and Route's fallback.
2. Read `configengine/overlay.go` around the null tag — to learn how a null layer value is treated.
3. Listed configengine merge/stack functions — to find the layer merge.
4. Grepped the merge entry in `configengine/layers.go` — led to `yamlengine.Merge`.
5. Read `yamlengine.Merge` doc — to confirm an upper null replaces the template's value.

No throwaway repositories created.
