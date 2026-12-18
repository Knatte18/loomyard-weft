---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/forecast.go#refusalUntil
    summary: The fallback cap's refusal names the counted sessions by kind only, such as running build 2, so the operator still cannot tell which session to close, which is the issue's third ask.
    fix: "In internal/shuttleengine/claudeengine/forecast.go, give accountForecast a separate list of the counted sessions' places, built in forecastAccount from the same ledger reads activeLaunches and openReservations use. Each running entry is its kind with the base name of ledgerEntry.Hub (sessionledger.go:57-60), and each reservation is its kind with the base name of reservation.Hub and reservation.Worktree (forecast.go:46-51). Name them in the cap refusal at forecast.go:341 in place of, or beside, the kind counts, such as `running build in models, orch in loomyard; reserved build in models/t1`. Do not add fields to activeLaunch: it keys the rate tallies in measureRates and is stored in the sample log's JSON. Update the expected refusal texts in forecast_test.go (the rows ARiseOfZeroUnderTheMinimumRefusesAThirdSessionNamingTheSessionsCounted and AnAccountWithNoReadingAndNoRateRefusesAThirdSessionCountingItsReservation, giving their ledger entries and reservation a Hub and Worktree), and the example in docs/reference/claude-accounts.md:187 and the sentence in doc.go:188. Unverified: how a launch outside any hub, whose Hub is empty, should read; name it by kind alone."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/pacing.go#resolvePacing
    summary: A claude.pacing.fallback_from of NaN, written .nan in YAML, passes the range check, and the fallback cap then never holds on a live reading.
    fix: "In resolvePacing in internal/shuttleengine/claudeengine/pacing.go, write the new check as `if !(written.FallbackFrom >= 0 && written.FallbackFrom <= 100) {`, so NaN is refused with the same pacingRefusal text."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/forecast.go:341
    summary: The refusal separates its running and reserved counts with a semicolon, and pickCandidate.reason appends its own semicolon and total, so the next auto line reads reserved none; total and mixes the two separators.
    fix: "In the cap refusal's format string at forecast.go:341, join the two groups with ` and ` in place of `; `, giving `running build 2 and reserved none`, or with a comma. Update the two expected texts in forecast_test.go (rows ARiseOfZeroUnderTheMinimumRefusesAThirdSessionNamingTheSessionsCounted and AnAccountWithNoReadingAndNoRateRefusesAThirdSessionCountingItsReservation) and the example `running build 2; reserved none` in docs/reference/claude-accounts.md:187 to match."
---

### [MEDIUM] The cap's refusal names sessions by kind, not which sessions they are

**Location:** `internal/shuttleengine/claudeengine/forecast.go#refusalUntil`

**Issue:** The issue asks to name the counted sessions in `lym beam status` beside the count, because nothing names the sessions counted, so the operator cannot see what to close (decision-record.md, What would help, third bullet).
The new refusal gives per-kind counts such as `running build 2; reserved none`.
A count such as `orch 3` spread over several hubs still does not say which hub or worktree holds a session to close.
The ledger already records each launch's `Hub`, and each reservation's `Hub` and `Worktree`.
The change description says the forecast keys launches by kind and model alone, but that only explains why `activeLaunch` lacks the place;
it does not meet the ask.
The refusal does reach `lym beam status` whole: `pickCandidate.reason` leads to `overview.NextReason`, and `AccountLines` prints it untruncated.

### [LOW] A NaN fallback threshold passes validation

**Location:** `internal/shuttleengine/claudeengine/pacing.go#resolvePacing`

**Issue:** `written.FallbackFrom < 0 || written.FallbackFrom > 100` is false for NaN, so `fallback_from: .nan` loads.
`reading.UsedPercentage >= pacing.fallbackFrom` is then always false at `forecast.go:241`, and the cap never holds on a live reading.
The config is a trust boundary; the existing `FiveHourTarget` check shares the gap, but this finding asks only about the new check.

### [NIT] The refusal's separator collides with the pick reason's

**Location:** `internal/shuttleengine/claudeengine/forecast.go:341`

**Issue:** `pickCandidate.reason` (`pickorder.go:249`) formats `"%s; total %s: %s"` around the refusal, so the next auto line reads `…: running build 2; reserved none; total …`.
The semicolon then separates both the count groups and the score part.

## Rejected

- Idle orchs left at `awaiting-input` (the issue's second ask): not a defect. `activeLaunches` counts a launch only while its last activity is within `activeSpan`, ten minutes, and that activity is the stamp that only PostToolUse, PreCompact and PostCompact hooks touch, else the transcript's mtime; an idle orch drops out on its own. The change description states this design decision, and the code bears it out.
- An existing machine config that lacks `fallback_from` resolving to 0: not a defect. `configengine`'s `load` fills template keys the merge lacks, so it resolves to 50.
- `fallbackCapHolds`'s `!read || A && B` without parentheses: not a defect. Go binds `&&` tighter than `||`; the cases for no reading, a reset reading, a reading under the threshold and exactly at 50 all give the intended result, and the `rated` early return matches the old `!f.rated` condition.
- The modified test rows at 60 %: not loosened. They still test a rise of zero under the minimum with the cap holding, now above the threshold; the below-threshold live reading is covered by the new 1 % row, and the edge by the 50 % row. The replaced no-reading row asserts more than before.
- Config reinterpretation under PATTERN-config-layers: not triggered. `pacing` is a machine key the machine layer never reconciles, and `fallback_cap` keeps its stored meaning as a count.
