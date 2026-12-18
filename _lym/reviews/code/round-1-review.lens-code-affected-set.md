```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff forces outside the lines it changes.

**Per change, the set found and whether it is covered**

1. **New key `claude.pacing.fallback_from`** (`PacingConfig.FallbackFrom`, `pacingSettings.fallbackFrom`, `pacingFallbackFromKey`, the `resolvePacing` check).
   - Template default (`template.yaml:29`): covered.
   - Machine category: covered. The whole `pacing` block is `CategoryMachine` (`config.go:88`), so the new key needs no entry of its own.
   - `resolvePacing` doc comment (`pacing.go:83`): covered.
   - Refusal text: covered. It names the key through `pacingRefusal`, which satisfies PATTERN-config-key-names.
   - `TestLoadConfig`: covered, both the resolved-struct literal (`config_test.go:83`) and the NaN row (`config_test.go:258`).
   - Docs: covered. The key lists in `docs/overview.md:614` and `docs/reference/claude-accounts.md:263` are updated, and the rule is described at `claude-accounts.md:181-185`.
   - Loader: covered. A config file without the key takes the template default through `LoadOrTemplate` (PATTERN-config-layers background, around line 137), so an existing config gets 50, not 0.
   - Reinterpretation: none needed. The key is machine-only, and machine files are never reconciled.
   - No stencil or spec mentions `fallback_cap` or `fallback_from`: the search of `_bolt/_lym/stencils` and `_bolt/_lym/specs` returned nothing.
2. **The rule for when the fallback cap holds** (`fiveHourResetSinceRead` replaced by `fallbackCapHolds`).
   - These all agree with the new rule: the comments in `accountreserve.go:24-25`, `doc.go:184-189`, `forecast.go:252-257` and `forecast.go:326-329`, `PacingConfig.FallbackCap`, the `template.yaml:28` comment, `claude-accounts.md:181-185` and the `TestAccountForecast_Refusal` doc comment.
   - No comment or doc outside the diff still gives the old rule that the cap lifts only after a reset. The search for "reset since it was taken" finds only updated lines.
   - Callers: `fallbackCapHolds` has one caller, `refusalUntil`. No other code called `fiveHourResetSinceRead`.
   - `accountreserve_test.go` subtests using `fallback_cap: 1` (lines 180, 200, 238) seed no five-hour reading, so the cap still holds for them, as their assertions expect: covered.
3. **Refusal message of the cap** (now ends `: running … and reserved …`).
   - `forecast_test.go:220,224` asserts the new form: covered.
   - `accountreserve_test.go:192` matches the substring `"1 sessions run or are reserved"`, which still matches: covered.
   - `pickorder.go:247` and `accountverbs.go:332` pass the text into NextReason, and `battencli/overviewaccounts.go:47` prints it whole with no truncation: covered.
   - `claude-accounts.md:187-188`, `doc.go:188-189` and `template.yaml:28` describe kind plus hub plus worktree: covered.
   - **`_lym/landing/summary.md` is not covered** (finding F1).
4. **New `ledgerEntry.activeOn` and `reservation.openOn`**: `activeLaunches` and `openReservations` now use them, so the forecast's counts and its place lists agree. Covered.
5. **`hubNameOfAccountDir` assumes the account directory sits three levels under the hub.**
   - `fabriclayout.ClaudeAccountsDir` defines that layout, and `forecast_test.go:238` pins the result through it: the expected `models/t1` would break if the layout changed.
   - The depth itself is a second copy of the layout outside `fabriclayout` (finding F2).
6. **Commit messages**: no `Pattern-Departure:` or `Loosened-Check:` trailer is needed or present. The test edits change usage from 10 to 60 percent, which adapts the rows to the new threshold and loosens no check. `e056e557` carries a `Root-Cause:` trailer. No PATTERN change is declared.

**Findings**

F1
- Severity: MEDIUM. Class: consistency.
- Location: `_lym/landing/summary.md`, the refusal bullet under "What changes" and the third bullet under "Design decisions".
- Summary: the change description says the refusal names sessions by kind with counts, citing ``running build 2; reserved Darn-Write 1``, and that it "names the counted sessions by kind and not by worktree". Fix commit `7818d719` changed the refusal to name kind, hub and worktree, as in `running build in models and reserved build in models/t1`, so both claims are now false.
- Evidence: `forecast.go:362-364` and `forecast_test.go:224` against the summary's lines quoted above.
- Fix: rewrite both passages to the kind-plus-hub-plus-worktree form, with an example matching the test.

F2
- Severity: LOW. Class: design.
- Location: `internal/shuttleengine/claudeengine/forecast.go:401-409`, `hubNameOfAccountDir`.
- Summary: the function inverts `fabriclayout.ClaudeAccountsDir` with three hard-coded `filepath.Dir` steps, so `claudeengine` holds its own copy of the hub layout. PATTERN-code-conventions ("a name or path that can go stale is one named constant") and PATTERN-single-repo-hub ("only fabric reads the layout") point the other way. A test pins the result, so drift would fail loudly rather than silently.
- Evidence: `forecast.go:408`, `fabriclayout/hubpaths.go:98-114`, `pattern/PATTERN-single-repo-hub.md:3`.
- Fix: add the inverse helper to `fabriclayout` beside `ClaudeAccountsDir`, or record the hub path as well as the account directory on the reservation, and use that.

No throwaway repository created.

Tool calls:
1. A grep across the repo for the refusal text, the old reset wording and `fallback_from`, plus the `accountverbs_test.go` assertion near line 491 and the stencils and specs, to find readers of the changed text and key outside the manifest.
2. A grep of `config.go` for how the pacing keys are categorized, plus other code that walks up three directory levels and the layout rules in pattern files, to check the machine-category wiring and the layout rule.
