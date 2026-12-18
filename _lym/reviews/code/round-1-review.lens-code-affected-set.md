```yaml
lens: code-affected-set
outcome: reported
```

I was asked to review the diff's affected set: everything outside the touched lines that calls, reads, asserts or describes what the diff changes.

**Per change, the set found and whether the diff covers it**

1. New key `claude.pacing.fallback_from` (`PacingConfig.FallbackFrom`, `pacingSettings.fallbackFrom`, `pacingFallbackFromKey`).
   - Template default in `template.yaml`: covered.
   - `resolvePacing` range check: covered. Its refusal goes through `pacingRefusal` and `keyName`, so the key is named through the helper (PATTERN-config-key-names): covered.
   - Doc comment of `resolvePacing`: covered.
   - `config_test.go` expected `PacingConfig`: covered.
   - No other place builds a `PacingConfig{...}` literal. `pickorder.go` returns only an empty `pacingSettings{}` on errors: nothing else to update.
   - `ConfigSpec` gives the whole `pacingKey` block `CategoryMachine` (`config.go:93`), so the new unit is a machine key with no new entry: covered.
   - An existing machine file that lacks the key gets the template's 50, because `configengine.load` fills missing template keys in memory (`configengine/config.go:195`): no gap.
   - The key lists in `docs/overview.md` and `docs/reference/claude-accounts.md`: covered.
   - PATTERN-config-layers reinterpretation: not triggered. `pacing` is a machine key, and `ConfigSpec` says the machine layer is never reconciled (`config.go:83`).
2. The rule for when the cap holds (`fiveHourResetSinceRead` replaced by `fallbackCapHolds`).
   - The only caller is `refusalUntil` (`forecast.go:340`), updated. No other reference to the old name remains (repo-wide grep).
   - Comments that describe the rule: `accountreserve.go`, `doc.go`, `pacing.go`, `template.yaml`, `forecast.go`'s `refusal` doc, the `forecast_test.go` doc, `docs/reference/claude-accounts.md`. All are updated and consistent. A grep for "reset since" / "fallback cap" across `shuttleengine`, `battencli`, `beamcli` and `dobbyengine` finds no stale wording.
   - Tests that set `fallback_cap: 1` in `accountreserve_test.go:180,200,238`: they still pass only if their fixture's five-hour reading is at least 50 % or absent. Whether they pass is the gate's call, not a finding here.
3. The refusal text now carries `: running …; reserved …`.
   - Readers: `pickCandidate.reason` (`pickorder.go:247`) leads to `overview.NextReason` (`accountverbs.go:332`), then `battencli.AccountLines` (`overviewaccounts.go:47`), then `beamcli/status.go:149`. `lym beam status` therefore shows the text whole, with no truncation.
   - No test, fixture or doc outside `forecast_test.go` asserts the old text (repo-wide grep).
   - No parser splits a reason or refusal on `"; "` (grep).
   - `kindCounts` and `kindCountsText` were already there and are already used by `accountverbs.go:232` and `accountadmit.go:105`; the diff only reuses them.
4. Rule documents and commit.
   - No `pattern/`, `PATTERN.md`, stencil or spec mentions the fallback cap, so nothing there is stale.
   - The directive declares no PATTERN changes.
   - The range has no `Pattern-Departure:` trailer. It has a `Root-Cause:` trailer on `refusalUntil`, which the diff changes.

**Findings**

- **LOW**, class `consistency`, at `internal/shuttleengine/claudeengine/forecast.go:341`.
  The new refusal separates its own parts with `; ` ("running build 2; reserved none"). `pickCandidate.reason` (`pickorder.go:249`) then appends `"; total %s: %s"` to that refusal. The `next auto` line in `lym beam status` thus reads `…: running build 2; reserved none; total …`: one separator now splits both the counts and the reason's score, so the reserved count runs into the score part.
  Evidence: `forecast.go:341`, `pickorder.go:247-249`, `overviewaccounts.go:47`.
  Fix: separate the running and reserved counts with a mark other than `; `, such as `, ` around a parenthesised group or ` and `, and update the expected strings in `forecast_test.go:219,223` and the doc example in `docs/reference/claude-accounts.md:187`.

No throwaway repository was created.

Tool calls:
1. A grep for the refusal text, the `PacingConfig` and `pacingSettings` literals, and fallback-cap mentions in the stencils, specs and `pattern/`: to see who asserts the message and who builds the config, which my context did not show.
2. `pacing.go:1-30` and `pacingRefusal`, plus a grep of `docs` for the overview and rule wording: to confirm the key constants go through the key-name helper and to look for stale doc text.
3. A grep of the Go comments in `shuttleengine`, `battencli`, `beamcli` and `dobbyengine` for the cap rule, plus `accountverbs.go:225-240`: to find stale comments outside the diff.
4. A grep for where `NextReason` and the "ranks first" reason are built: to trace how the refusal reaches `lym beam status`.
5. A grep for parsers that split on `"; "`: to check whether the new separator breaks any reader.
