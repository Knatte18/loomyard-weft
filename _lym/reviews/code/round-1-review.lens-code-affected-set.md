```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering everything outside the touched lines that the changes force.

**Per-change set:**
- `withRiskBudget` overlays the Code-Review budget onto `loomCfg` in `wire`. Readers of the budget:
  - Covered (they take `loomCfg` after the overlay): `loomSegmentBudgets`, `loomSegmentSettings`, `segmentAssistBounds` and the `c.cfg` consumers (`wiring.go:1264`, `1272`, `767`, `1431`), the status routing through `c.shedPaths.MaxBounces` (`arm.go:284`), and the recipe entry gates, which read `Env.Segments[...].MaxBounces` (`shedbuild/entrygate.go:132`).
  - Not covered: `codeBudgetZero` (`landingdeps.go:728-734`) feeding `ParentAlign.judgeFixerChange` (`landingshed/parentalign.go:434-443`), and `perchHardCap` (`circling.go:355-384`) behind `lym loom circling`'s `hardCap` seam (`circling.go:313-315`).
  - Correctly out of scope: `beamcli/deps.go:298-305` reads the prime's own config, which by its comment no run profile reaches.
- New `gate.risk` keys:
  - Guard categories are classified in `ConfigSpec`, so `TestModules_EveryTemplateKeyClassified` covers them.
  - The template, the `gateslot` doc, the `gatecli` doc and `docs/overview.md:1037-1039` are updated.
  - The green fingerprint (`green.go:333`) takes `InertPaths` but not `Risk`. I did not verify whether that matters, so there is no finding.
- `Inert` refactored onto `matchesPattern`: behaviour unchanged, and the callers and `TestConfig_Inert` are unaffected.
- New messages: `RiskHighPathsKeyName` and `RiskProfileKeyName` render through `configengine.KeyName`, which satisfies PATTERN-config-key-names.
  - The unknown-profile refusal has a reaching test (`riskbudget_integration_test.go:158-162`), but its way forward is partly wrong (finding 3).
- `runprofile/doc.go`: the new exception paragraph is consistent. `docs/overview.md:559-561` still describes only seeding, but the gate entry at `:1039` covers the risk route.
- PATTERN changes: the directive declares none, and no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers appear in the range. No stencil changes.
- Change description: one claim about status and pause is contradicted by `cli.go:368` (finding 4).

**Findings:**

1. **MEDIUM, design:** `internal/loomcli/landingdeps.go:728` — `codeBudgetZero` reads the Code-Review budget without the risk overlay, so Parent-Align misjudges whether a review follows.
   - Evidence: `landingdeps.go:730-734` calls `loomengine.LoadConfig` and checks `cfg.Caps(PerchCode).Soft == 0` on the layered config. `parentalign.go:434-443` skips the cap check on the fixer change when the review is "not off".
   - Effect: a low-risk profile whose block sets `code.max_bounces: 0` (template `speed` darn `0/1`, `runprofile/template.yaml:36`) zeroes the engine's Code-Review. Parent-Align still sees the layered budget, so the fixer's change is never checked against the caps. The reverse holds for a high-risk raise from 0.
2. **MEDIUM, design:** `internal/loomcli/circling.go:355` — `perchHardCap` resolves the Code-Review hard cap from the un-overlaid `loom.yaml`, so `lym loom circling` enforces and reports a cap different from the one the engine runs.
   - Evidence: `circling.go:364-375` loads the config fresh and calls `cfg.Caps(perch)`. `circling.go:313-315` wires it as the `hardCap` seam.
   - Effect: under the template `wide` profile the engine's darn hard cap is 4 (`runprofile/template.yaml:83`), while circling uses the layered value.
3. **LOW, consistency:** `internal/loomcli/riskbudget.go:82` — the unknown-profile refusal's way forward opens with `Lookup`'s "name a known profile in the task's profile field" (`runprofile.go:112`).
   - That step cannot fix a name taken from `gate.risk.*_profile`. The agent is pointed at the wrong field first, and the correct step comes only after it.
4. **LOW, consistency:** `_lym/landing/summary.md` ("To check by hand", first bullet) — it claims an unknown profile fails every loom wiring "including the status and pause verbs".
   - Evidence: status and pause take `wireLightweight` (`internal/loomcli/cli.go:368`, `arm.go:259-262`), which never calls `withRiskBudget`, so the claim is false for them.

**Tool calls:**
1. grep for `inert_paths` and the profile-timing doc lines across the repo: to find docs and fixtures describing the gate keys, which the manifest lacked.
2. grep of `green.go`/`keynames.go` for the inert keys: to check whether the green fingerprint should carry the new keys; not in context.
3. grep of specs and `docs/overview.md` for `max_bounces` and run-profile wording: to find docs on where the budget comes from; not in context.
4. Read of `docs/overview.md:555-574`: the runprofile entry, to check whether it is stale; not in context.
5. grep of `loomrecipe`/`shedrecipe` for the Describe entry gate's budget read: an untraced reader of the code budget.
6. grep of `shedbuild/entrygate.go` `RowEntryGate`: to confirm entry gates read the overlaid segment budget; not in context.

I created no throwaway repositories.
