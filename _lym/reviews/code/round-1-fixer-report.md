---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed replacement put a colon clause with its own commas inside the sentence's list, so the next list item read as part of it and the line broke the length limit. The list now says `the time its current refusal ends`, and a following sentence defines that time, with `no known reset` so it covers a five-hour window with no live reading."
---

## Changes

- F1 (`96f3d727e`): `refusalUntil` in `internal/shuttleengine/claudeengine/forecast.go` returns a five-hour reset only when the account holds a five-hour reading whose reset lies after now, else the zero time.
  Its doc comment names that case, and `_lym/landing/summary.md` lists it under `none`.
  No test added or changed, so no red-check.
- F2 (`e9450875f`, reworded in `90e0325e2`): `docs/reference/claude-accounts.md` describes the printed time as the end of the current refusal.
- Self-check S1 and S2 (`90e0325e2`): split the over-long added lines, reworded the reference sentence, and made the `ShowAccounts` doc comment say `no known reset`.
- Self-check S3 (`acdad5c0d`): the `Long` help of `lym claude account show` in `internal/claudecli/cli.go` describes the end of the current refusal.
- Self-check, summary: `_lym/landing/summary.md` now limits the five-hour reset bullet to a window with a live reading, and the new bullet is wrapped.
  `lym loom validate-description` passes after the last edit.
- Gate finding on `internal/shuttleengine/claudeengine/forecast.go:234`, a wrapped comment line: rewrote the `refusalUntil` doc comment's last case as two sentences, one per line.
  The commit's subject names it G1.

The gate passed on `./internal/shuttleengine/claudeengine` after F1, on that package and `./internal/claudecli` after the self-check fixes,
and on `./internal/shuttleengine/claudeengine` after the comment repair.

## Self-check

- fix-code-correctness, LOW, added lines over the length limit: fixed (S1).
- fix-consistency, LOW, reference-doc line over the limit (duplicate of the above): fixed (S1).
- fix-consistency, LOW, doc comment line in `forecast.go` over the limit (duplicate): fixed (S1).
- fix-consistency, LOW, summary's five-hour bullet unqualified and the new bullet over the limit: fixed.
- fix-proposal, LOW, F2's proposed sentence parses ambiguously and runs long: fixed-differently (S2), as a separate sentence.
- fix-proposal, LOW, `no reset ends it` omits `known` in the reference doc and the `ShowAccounts` doc comment: fixed (S2).
- fix-affected-set, MEDIUM, `account show` help text still describes the stored block: fixed (S3).

## Disputed

## Deferred

## Rulings
