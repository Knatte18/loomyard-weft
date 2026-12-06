```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the decision record's goal points and its added entry.

**Per change:**
- **C1** (`forecast.go`: `fiveHourResetSinceRead`, plus the new condition in `refusalUntil`) traces to added entry A1 ("A reset five-hour window lifts the fallback cap") and to goal point G2 ("admits sessions up to its normal bound").
- **C2** (the `refusal` doc comment in `forecast.go`) is forced by C1.
- **C3** (the comments in `doc.go`, `accountreserve.go`, `pacing.go` and `template.yaml`) is forced by C1: these comments describe the cap, and C1 makes them stale.
- **C4** (the two new rows in `TestAccountForecast_Refusal`, and its doc comment) is forced by C1. These are the tests of the changed behaviour.

**Per decision:**
- **G1:** "A 5-hour reading whose window has reset since it was taken reads as 0 % used, not as an unknown rate." Built by C1. The forecast already read such a window as 0 % (`forecast.go:193-197`); C1 removes the unknown-rate cap that still applied to it.
- **G2:** "An account whose weekly window was read fresh, and whose 5-hour window has reset, admits sessions up to its normal bound." Built by C1. The new test row pins it with `active: 4`.
- **G3:** "When lym does need a fresh reading ... it takes that reading itself." The parent's A1 overrides this point ("Taking a usage reading from lym itself is out of this task"). No change builds it, which is correct.
- **A1:** Built by C1, C2, C3 and C4. The no-reading clause is built by `fiveHourResetSinceRead` returning false when no five-hour reading exists. The row `AnAccountWithNoReadingAndNoRateRefusesAThirdSession` pins it. One part of A1 is built differently from its text; see finding 1.

**Findings**

1. MEDIUM · decision · `internal/shuttleengine/claudeengine/forecast.go:312`
   - **Summary:** The code keeps the cap on an account whose readings have no five-hour window, but A1's text lifts it there. A1's first sentence holds an unrated account to the cap "only while its five-hour window holds a live reading, its reset still ahead". Its only stated exception is "An account with no reading at all keeps the cap." Take an account whose usage record holds a seven-day reading and no five-hour one (`lacking` is true at `forecast.go:194-195`). Its five-hour window holds no live reading, so A1's text lifts the cap. The diff keeps the cap: `fiveHourResetSinceRead` returns false for an absent window, so `refusalUntil` still applies it.
   - **Evidence:** `_lym/landing/summary.md` states this as the writer's own design decision ("An account whose readings never held a five-hour window keeps the cap too"). The decision record's A1 entry, line 40, says otherwise.
   - **Fix:** Leave the code in place and defer to the run's parent. The parent either rules that A1's "no reading at all" covers a missing five-hour window, or the cap must also lift when the account has readings but its plan lacks a five-hour window (`!f.rated && !(five.lacking || f.fiveHourResetSinceRead(now))`). Only the parent can settle what the record means, and the fixer cannot change the record.

No change in the diff is unrequested scope.

Outside this lens: `docs/reference/claude-accounts.md:169` still states the old unconditional cap ("An account with no rate admits up to `claude.pacing.fallback_cap` sessions"). This is a doc C1 makes stale and the diff leaves unchanged; the code-affected-set lens owns it.

I made no tool calls and created no throwaway repositories.
