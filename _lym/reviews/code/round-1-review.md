---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/forecast.go#refusalUntil
    summary: A five-hour refusal on a window with no live reading, never read or with its reset passed, reports now plus five hours as blocked until, a time that is no window's reset and slides forward on every call.
    fix: "In `refusalUntil`'s five-hour branch (forecast.go:241-246), return `now.Add(five.resetsIn)` only when `f.usage.Windows[fiveHourWindow]` holds a reading whose `time.Unix(reading.ResetsAt, 0)` lies after `now`, the same test `forecastAccount` uses at forecast.go:183; otherwise return the reason with the zero time, so `ShowAccounts` prints `none`. Extend `refusalUntil`'s doc comment (forecast.go:230-233) to say the time is also zero when the refusing five-hour window has no live reading, since no known reset ends that refusal. In `_lym/landing/summary.md`, add that case to the `none` bullet of the case list. No new test is required: the case is a display string, not critical by the rubric's measure."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:283
    summary: The reference doc for `lym claude account show` still says it prints the time a usage limit blocks the account until, while the diff makes that time the end of the current refusal.
    fix: "In docs/reference/claude-accounts.md:283, replace `the time a usage limit blocks it until,` with `the time its current refusal ends: a usage limit's block's end, or the reset of the window that refuses, and none when nothing refuses or no reset ends it,` keeping the rest of the sentence."
---

### [MEDIUM] Five-hour refusal with no live reading reports a fabricated reset

**Location:** `internal/shuttleengine/claudeengine/forecast.go:241-246`

**Issue:** `forecastAccount` sets `resetsIn` to the window's whole length (forecast.go:178) and overwrites it only for a reading whose reset lies ahead (forecast.go:183-184).
A window never read, or whose reading's reset passed, keeps `used` 0 and `resetsIn` 5h,
yet a high enough burn forecasts it over the target, and `refusalUntil` then returns `now.Add(5h)`.
That time is no window's reset, as the board entry's Idea asks for, and it moves with `now` on every call.
The doc comments at forecast.go:231 and accountverbs.go:150-151 describe the time as the reset of the refusing window, which this case contradicts.
The seven-day branch has no such case: `weekSpent` needs `used >= 100`, which only a live reading sets.

### [MEDIUM] Reference doc still describes the stored block

**Location:** `docs/reference/claude-accounts.md:283`

**Issue:** The doc says `lym claude account show` prints "the time a usage limit blocks it until".
After the diff the line prints the end of the current refusal, including a window's reset, and `none` under the fallback cap.
The repository's reference doc for the verb is left describing the old behaviour.

## Rejected

- code-correctness LOW, unmapped account prints a blocked-until time (accountverbs.go:206-216): the account still refuses and the time is that refusal's end, which is what the line's doc comment promises; before the diff such an account printed a stored time too.
- code-tests LOW, five-hour row duplicates the setup of `AnAccountThatAdmitsNoSessionIsTakenWhenNoOtherHoldsALogin`: that subtest pins the auto-pick reason, a different behaviour; the new rows form one table-driven test of one behaviour, the blocked-until column across refusing checks, which is the shape the test-economy rule asks for.

## Focus notes

- Focus 2, several checks refusing at once: the first check in order wins, and the time returned is the end of the refusal the line prints. A live block that ends before a five-hour reset reports the block's end, which matches the printed reason. No finding beyond F1.
- Focus 3, other consumers of `BlockedUntil`: `AccountOrder`, `accountUsageOf` (feeding the overview and board views), `orderCandidates` and the renew reason each read it only while `blocked(now)` or `!hasHeadroom` holds, so none shows or orders by a passed block.
- Focus 4, the new test rows: each fails on the base code, which prints the seeded passed block; the live-block path stays pinned by the existing row at accountverbs_test.go:379-385.
- Focus 5, change description and `Root-Cause:` trailer: the trailer names the defect the diff removes. The summary's case list matches the code except the F1 case. The `two-way` door holds, since the diff changes only a printed report line; blast radius `claudeengine` covers it.
