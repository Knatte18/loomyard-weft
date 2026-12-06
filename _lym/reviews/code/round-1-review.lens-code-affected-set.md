```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches, and whether the diff left any of it wrong.

**Per change, the set found and whether it is covered:**

1. **`refusalUntil` skips the fallback cap once an account's five-hour reading has reset since it was read** (`forecast.go:312`, new `fiveHourResetSinceRead` at `forecast.go:224`).
   - Callers:
     - `accountadmit.go:36` (`refusal`)
     - `pickorder.go:157` (ranking and the reservation pick)
     - `accountverbs.go:207` (the account lines and `blocked until` of `beam status`)
     - `forecast.go:281`

     All of them go through the one `refusalUntil`, so every admission path gets the lift. Covered.
   - Refusal message text (`forecast.go:313`): unchanged and still true when the cap fires. Covered.
   - Tests that rely on the cap:
     - the `fallback_cap: 1` cases at `accountreserve_test.go:94/114/152` use `reservingEngine` with no usage record, so the cap still holds.
     - The `battencli/accountpick_integration_test.go:173` comment covers an account with no measured rate and no reading, and is still true.
     - The `loomcli/smoke_drivingsurface_test.go:119` comment describes a past failure; it is not affected.

     Covered.
   - `TestAccountForecast_Refusal` rows: updated in the diff. Covered.
2. **Doc comments** (`doc.go:153-155`, `accountreserve.go:24-25`, `pacing.go:44-45`, the `refusal` comment at `forecast.go:277-279`): updated in the diff. Covered.
3. **`fallback_cap` comment in `template.yaml:27`**: updated. Covered.
4. **Meaning of the config key `claude.pacing.fallback_cap`**: its value is still a count of sessions; only the condition under which the engine applies it narrows. No value a hub chose needs rewriting, so no `configreg.Reinterpretation` is due under `PATTERN-config-layers` (`pattern/PATTERN-config-layers.md:207`). `docs/overview.md:537` only lists the key, so it needs no change. Covered.
5. **User reference doc `docs/reference/claude-accounts.md:169`**: still states the old unconditional rule. Not covered; see the finding.
6. **Commit message**: the `Root-Cause:` trailer names the defect the diff removes in `refusalUntil` (`git log` of 5218e6212). There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. Covered.
7. **Declared PATTERN changes**: the directive declares none. Nothing to check.

**Findings:**

- **MEDIUM, consistency.** `docs/reference/claude-accounts.md:169`: the user reference still says "An account with no rate admits up to `claude.pacing.fallback_cap` sessions, 2 by default." It does not say the cap lifts once the five-hour reading has reset since it was taken, so it now contradicts the code (`forecast.go:312`) and the updated comments in `template.yaml:27` and `doc.go:154`.
  - Evidence: `docs/reference/claude-accounts.md:169-170`, `forecast.go:312`.
  - Fix: add the exception after line 169, matching the wording in `doc.go`: the cap lifts once the account's five-hour reading has reset since it was taken, and that window then starts afresh at 0% used.

Tool calls:
1. Searched docs, stencils and Go for prose describing the fallback-cap rule: the reading covered only `fallback_cap` key hits, not paraphrases of the rule.
2. Read the config reinterpretation rule in `pattern/PATTERN-config-layers.md` and the integration tests that rely on the cap: neither was in context.
3. Read `reservingEngine` and the smoke test comment, to check whether the tests that rely on the cap use reset readings.
4. Searched the cap tests in `accountreserve_test.go` for their usage fixtures, for the same reason.

I created no throwaway repository.
