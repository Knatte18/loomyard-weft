---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:169
    summary: The user reference still states the fallback cap as unconditional, which contradicts the changed refusalUntil and the updated template.yaml and doc.go comments.
    fix: "In docs/reference/claude-accounts.md, after line 169 (\"An account with no rate admits up to `claude.pacing.fallback_cap` sessions, 2 by default.\"), add one line on its own: \"The cap lifts once the account's five-hour reading has reset since it was taken, since that window then starts afresh at 0 % used.\" Leave line 170 as it is."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/forecast.go:312
    summary: An unrated account whose readings hold a seven-day window but no five-hour window keeps the cap, while the added entry's text holds the cap only while the five-hour window holds a live reading.
    fix: "Leave the code in place; this is the run parent's ruling. Choice one: accept the code's reading, that an account with no five-hour reading counts under the entry's \"no reading at all keeps the cap\" (the change description already states this as a design decision). Choice two: lift the cap for such an account too, by changing the condition at forecast.go:312 to skip the cap when `f.window(fiveHourWindow).lacking || f.fiveHourResetSinceRead(now)`, and add a row to TestAccountForecast_Refusal with a seven-day-only usage record, active 2, and no refusal."
---

The change makes `refusalUntil` skip the fallback cap for an unrated account whose five-hour reading has reset since it was taken.
Every admission path (`accountadmit.go:36`, `pickorder.go:157`, the `beam status` lines at `accountverbs.go:207`) reaches the cap only through `refusalUntil`, so one change covers them all.
The reset test `!time.Unix(ResetsAt, 0).After(now)` is the exact negation of the forecast's own `reset.After(now)` at `forecast.go:196`, so the cap lifts exactly when the forecast reads the window as 0 % used with its whole length left.
A missing `resets_at` never reaches the record, since the writer at `accountverbs.go:432` refuses it.
The five-hour forecast and seven-day limit refusals still run before the cap, unchanged.
The lift row fails on the old code (`active: 4` against a cap of 2), and the no-reading row covers a case no existing row does.
The `Root-Cause:` trailer names the defect in `refusalUntil` that the diff removes.
The `two-way` door holds: no stored value of `claude.pacing.fallback_cap` needs reinterpreting, only the condition under which the engine applies it narrows.

### [MEDIUM] The user reference still states the old unconditional cap

**Location:** `docs/reference/claude-accounts.md:169`
**Issue:** The line "An account with no rate admits up to `claude.pacing.fallback_cap` sessions, 2 by default." carries no exception, while the code now lifts the cap once the five-hour reading has reset, and the diff updated the same rule in `doc.go`, `pacing.go`, `accountreserve.go` and `template.yaml`.
An operator reading the reference is told the cap binds where it no longer does.

### [MEDIUM] A plan without a five-hour window keeps the cap, against the added entry's literal text

**Location:** `internal/shuttleengine/claudeengine/forecast.go:312`
**Issue:** The added entry holds an unrated account to the cap "only while its five-hour window holds a live reading", naming only "no reading at all" as the case that keeps it.
An account whose usage record holds a seven-day reading and no five-hour one has no live five-hour reading, yet `fiveHourResetSinceRead` returns false for the absent window, so the cap still applies.
The change description states this as the writer's own design decision.
The entry's rationale speaks only of a reset window, so either reading is defensible, and the call belongs to the run's parent.

## Rejected

- Correctness lens's note that an account with both windows reset loses the cap while an account with no reading keeps it: the added entry sets exactly this split, so it is a finding against the answer key.
- Handler's check that the `two-way` door is wrong because `fallback_cap` changes meaning: the key's value is still a count of sessions and no hub's stored value needs rewriting, so no reinterpretation is due and a revert undoes the change.
