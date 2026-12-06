## Goal

````markdown
Imported from [issue #403](https://github.com/Knatte18/loomyard/issues/403).

## Seen

A hub on one account ran two task runs, and a third released task did not start.
`lym beam status` showed it as `waits on account room on A [1]`, and the account lines read:

```
A [1]  5h  0% · read 13h 39m ago · stale · forecast 0% · resets in 0m
       7d  27% · read 0m ago · forecast 27%
next auto: A [1]: no account with a login admits the session, and it ranks first of them though no rate is measured on it yet,
  and 2 sessions run or are reserved on it, the most an account without one takes
```

The 5-hour window's reading was taken before its reset, so it is stale, and the account is treated as having no measured rate.
An account without a measured rate takes at most two sessions.
The weekly window was read the same minute at 27 %, and the account was far from either limit.
Nothing refreshes the stale 5-hour reading while the two running sessions work, so the third run waits until one of them ends.

## Expected

A 5-hour reading whose window has reset since it was taken reads as 0 % used, not as an unknown rate.
An account whose weekly window was read fresh, and whose 5-hour window has reset, admits sessions up to its normal bound.
When lym does need a fresh reading before it admits a session, it takes that reading itself, rather than waiting for a running session to end.

## Workaround

None; the run waits until a running session on the account ends.
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): A reset five-hour window lifts the fallback cap; lym takes no reading itself

Decision: An account with no measured rate is held to claude.pacing.fallback_cap only while its five-hour window holds a live reading, its reset still ahead. Once that window's reset has passed since its reading, the account admits by the forecast and the seven-day limit alone, up to beam.max_runs. An account with no reading at all keeps the cap. Taking a usage reading from lym itself is out of this task and goes to a board note.

Rationale: The forecast already reads a reset window as 0% used with its whole length left, so the cap guards nothing once the window has reset. A reading taken by lym needs a new call to Claude's usage endpoint with the account's login, a new external boundary that this bug fix does not need once (a) holds.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - no-five-hour-window-keeps-cap (class decision, severity MEDIUM, open in rounds 1)
  - reference-doc-states-unconditional-fallback-cap (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
