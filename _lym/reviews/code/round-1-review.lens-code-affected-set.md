```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`windowRoomScore` scale changes (share of target × pacing horizon / window horizon), and a lacking five-hour window now goes through the formula.**
   - Readers and descriptions: `doc.go:178-181`, `template.yaml:31`, `docs/reference/claude-accounts.md:230-232`, `docs/overview.md:543-545`. All are updated.
   - Asserted outputs: `accountverbs_test.go:271,284,431` are updated.
   - `pickorder_test.go:149` checks only factor names and is unaffected.
   - The "points an hour" comments in `forecast.go:103,143,149,155` and the `resume_test`, `launchroom_test` and `forecast_test` comments describe rates, not factor scores. They are still true.
   - `pickRecord` and `factorScore` keep their JSON shape. Ledger records written earlier carry the old-scale scores, but they are only for display.
   - Covered, with one wording gap: see finding 2.
2. **`weeklySpendScore` is divided by the even pace.**
   - Same doc and template set as change 1, all updated.
   - The `config_test.go:83` weights fixture is unchanged and is still valid.
   - Covered.
3. **What a `claude.pacing.weights` value achieves changes.** Weights tuned against the old scales now give a different balance.
   - Rule: `PATTERN-config-layers` (Config reinterpretation).
   - `configreg` holds no `Reinterpretation` for claude, and no load warning flags a weights value that is already set.
   - Not covered: see finding 1.
4. **Commit messages.**
   - `Root-Cause:` on 0374e5410 and the figure it quotes: see finding 3.
   - No `Pattern-Departure:` or `Loosened-Check:` trailers.
   - Declared PATTERN changes: none, so nothing to land.
5. **No stencil or spec in this repository names the factors.** A grep found no stencil hit. Covered.

**Findings**

1. MEDIUM, decision. Location: `internal/shuttleengine/claudeengine/pickorder.go:84,97` (and the claude entry in `internal/configreg/configreg.go`).
   - Summary: the diff rescales both pick factors, roughly ÷95 for `window_room` and ×1.68 for `weekly_spend`. A `claude.pacing.weights` value already set in some layer now weighs differently, and neither a `configreg.Reinterpretation` nor a load warning flags it.
   - `PATTERN-config-layers` says a meaning change ships a reinterpretation that rewrites or flags the value. That mechanism covers only the hub base file and never touches a machine file, yet `docs/reference/claude-accounts.md:240-241` says every `claude.pacing` key is set in the machine layer.
   - Whether this is a meaning change the rule covers is the parent's call.
   - Evidence: `pattern/PATTERN-config-layers.md` "Config reinterpretation" section; `template.yaml:29-31` (old text "every factor scores in points an hour"); `configreg.go:160-182` (no claude Reinterpretations).
2. LOW, consistency. Location: `internal/shuttleengine/claudeengine/template.yaml:31`, `internal/shuttleengine/claudeengine/doc.go:179`, `docs/reference/claude-accounts.md:232`.
   - Summary: these state without condition that an unused window, or one the plan lacks, scores 1.
   - Per `pickorder.go:96-97`, an unused window scores `pacing.horizon / min(resetsIn, pacing.horizon)`. That is 2 when `claude.pacing.horizon` is 10h, since `resolvePacing` puts no upper bound on the horizon (`pacing.go:78-89`). It also scores below 1 with a measured session rate.
   - `pickorder.go:89` correctly conditions the claim on the reset lying past the pacing horizon.
3. NIT, consistency. Location: commit 0374e5410 `Root-Cause:` trailer, and `_lym/landing/summary.md:23`.
   - Summary: both quote the old `weekly_spend` as "a value near 0.5". The observed case the entry quotes is 0.41 for B, and A's old value computes to about 0.72 (21/29).
   - The figure is loose but does not change the root cause named.
   - Evidence: `decision-record.md:10,23`; `pickorder.go:82-84`.
4. LOW, consistency. Location: `docs/overview.md:544`.
   - Summary: "Each is scored against an even pace" fits `weekly_spend` only.
   - `window_room` is scored as a share of the five-hour target over a share of the pacing horizon. That is no pace, and `claude-accounts.md:235` calls it an "even reference".
   - Evidence: `pickorder.go:97`.

**Tool calls**
- grep for the factor names and "points an hour" across Go, md and yaml: I needed the full set of readers and assertions outside the diff.
- sed over `claude-accounts.md:195-245` and `doc.go:130-190`, plus a grep for "lacks/absent" in the docs: I needed the unchanged text around the changed doc lines.
- ls for a CHANGELOG and a grep for other readers of the pacing weights and stencils: I needed to know whether further members of the set exist.

I created no throwaway repository.
