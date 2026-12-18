```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions that act on the same state, and each criterion and constraint against the decisions it touches.

**Pairs checked:**
- D1 / D11: held. `size` is in D1's tenter-release list.
- D1 / D2: held. D2 rests on v0.13.0 and D1 bumps lym past it.
- D1 / D13: held. The shipped policy stays equal to tenter's fixture, and D13 only checks the approved copy.
- D2 / D4: held. Both the outer and the nested start grant the agent cache, and it is no link.
- D2 / D5: held. The nested lym sets the tent settings again, and `env.keep` passes them on. Inside a tent the host `~/.nuget/packages` exists through its read grant.
- D2 / D10: held. A nested start counts `namespaces` and `proc` as the outer start's.
- D2 / D11: held. The nested directory lies in the outer private `/tmp` and counts against its 8 GiB.
- D2 / D12 (and D12's criterion): broken (finding 6).
- D3 / D5: held for NuGet's existence rule.
- D3 / D6: held. A toolchain installed elsewhere is not reached.
- D4 / D5 (cache creation versus tent settings): broken (finding 3).
- D4 / Constraint `PATTERN-lym-files` (Codex `writable_roots`): broken (finding 1).
- D4 / D6 / D13 (one check start): held.
- D4 / D9: held. D9's rationale rests on the per-hub cache, which D4 keeps.
- D5 internal (C# row versus the farm row's `run_settings`): broken (finding 2).
- D5 internal (dropping `npm_config_cache` versus its rationale "keeps untented sessions as they are"): broken (finding 4).
- D5 / D6, Rust (`CARGO_HOME` moved, `~/.cargo/bin` exec): held as stated; the Open risks already carry it.
- D5 / Constraint "a name under both keep and set refuses the load": held. D1 moves `GOCACHE` and `GOMODCACHE` out of `env.set`. `GOTOOLCHAIN` is already in `env.keep` (grants.yaml:428) and `GOPROXY` stays only in `set`.
- D7 / Constraint on `except` beneath a private place: held. `/etc` is under no place.
- D10 / D13 (two refusals of an outdated approved copy): broken (finding 5).
- D10 / D2: held.
- Criteria D1, D3, D7, D8, D9 and D11 against their decisions: held.
- Criterion D13 against D4: held.
- Criterion D5 against D5: held, apart from finding 4.

**Findings:**

1. **BLOCKING, design.** decision-record.md D4 (last Decision line) against the Constraints line on `PATTERN-lym-files`.
   - D4 asks the Codex `writable_roots` to name the per-hub agent cache.
   - That setting is a static shipped list whose only expansion is a leading `~/`. There is no hub placeholder, and `configuredWritableRoots` only makes entries absolute.
   - So the per-hub directory can only be spelled as a literal path in the template. That breaks the record's own constraint that the path is named only in `internal/lymdirs`.
   - The other way to meet it is naming the parent `~/.cache/lym-agent/`, which breaks D4's bound that no hub reaches another hub's cache.
   - Evidence: internal/shuttleengine/codexengine/template.yaml:7, internal/shuttleengine/codexengine/config.go:196-202.

2. **MEDIUM, design.** decision-record.md D5, C# bullet.
   - The C# tent block takes both `DOTNET_CLI_HOME` and `NUGET_HTTP_CACHE_PATH` beneath the agent cache, and "the farm row's first-run variables".
   - The farm row's `run_settings` set those same two variables to `{home}` and `{temp}/nuget-http`, and `NUGET_PLUGINS_CACHE_PATH` to `{temp}/nuget-plugins`.
   - D5 says a tent setting may hold only `{agent_cache}` or a leading `~/`. So which values win, and whether the `{temp}` and `{home}` entries are taken, is left undecided.
   - Evidence: internal/langtable/languages.yaml:118-130.

3. **MEDIUM, design.** decision-record.md D4 ("creates the cache and each subdirectory its row's tent settings name") against D5's host-path rule.
   - Not every tent setting is a directory: `GOTOOLCHAIN=local` and the farm row's `=1` and `=true` flags are not.
   - A host-path setting such as `NUGET_FALLBACK_PACKAGES=~/.nuget/packages` would be created by D4 before D5's "set only when that path exists" runs.
   - That defeats D5's guard against NuGet's missing-fallback failure, and D3's "a machine that moved a cache gets no rule for the default path".
   - D4 should create only the values that open with `{agent_cache}`.
   - Evidence: decision-record.md D4 and D5; internal/tenting/tenting.go:368 (creation runs before any other step today).

4. **MEDIUM, design.** decision-record.md D5, TypeScript bullet against D5's Rationale.
   - Dropping the session setting `npm_config_cache=~/.npm/agent-sessions` changes untented TypeScript sessions. They fall back to the user's `~/.npm` and its `_npx` cache.
   - The setting exists for exactly that reason: a stale `_npx` package runs even with `npm_config_yes=false`.
   - This contradicts the Rationale "a tent block, not the session settings, keeps untented sessions as they are". The session setting should stay beside the tent block.
   - Evidence: internal/langtable/languages.yaml:257-264.

5. **MEDIUM, design.** decision-record.md D10 against D13.
   - tenter's own refusal under `required: true` gives "drop required: true and approve again" as its way forward.
   - D13's old-copy check keys only on the `agent_cache` placeholder. A copy the operator re-approves without `required` still passes every lym check, and its starts run without `namespaces`.
   - D10's rationale calls that case meaningless. Neither D10's bound nor D13's check covers it: the check should also refuse a copy without `required: true`, or the bound should state the gap.
   - Evidence: tenter v0.12.0 cli/command.go:571-572.

6. **LOW, consistency.** decision-record.md D12 and the D12 acceptance criterion against D2.
   - D2 gives only a nested start tenter's `TMPDIR`. tenter sets no variable for an outer start's places, and the policy keeps the caller's `TMPDIR`.
   - So "names … tenter's `TMPDIR` in place of … lym's temp-root `TMPDIR`" in `docs/overview.md` is true only for nested starts. The record never says what an outer session's `TMPDIR` is once `${tmpdir}` goes.
   - Evidence: tenter v0.12.0 docs/grants-file.md:285 ("tenter sets no variable for the places"); internal/tenting/agentpolicy/grants.yaml:428 (`TMPDIR` in `env.keep`).

Tool calls:
- Read grants.yaml lines 420-446 and languages.yaml lines 104-130 and 252-268: the context held only grep hits of the policy's `env` section and of the language rows' session and farm settings, not their values.

No throwaway repositories were created.
