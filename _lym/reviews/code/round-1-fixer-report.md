---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed row in TestWait_LogsSessionStateBesideItsClassification cannot hold: that test requires the parser-engine Result to DeepEqual the plain-engine Result (waitshadow_test.go:331), and a died API-error row makes DeathCause differ between them. The row went into TestRun_Wait_Classification (wait_test.go), which drives Wait over a session-signal engine to a died outcome."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- **F1** (commit `35a536d6e`): `TestRun_Wait_Classification` gains the row "a session that stalled on an API error and then died reports the stall".
  It seeds `START` and `STOP:what now?`, marks that turn end an API error through a new `apiErrorLine` row field, then flips liveness to dead.
  It asserts `DeathCause == "api-error"` and `APIError == "overloaded"` as literals.
  The new `wantDeathCause` and `wantAPIError` fields default to empty, so every other row now also pins that a run with no stall reports none.
  Proposed change not made: a row in `TestWait_LogsSessionStateBesideItsClassification`, for the reason in the frontmatter.
  Red-checked: I inverted the guard in `finalize` to `outcome == OutcomeDied && stopped`.
  `lym gate test ./internal/shuttleengine -- -run TestRun_Wait_Classification` then failed the new row at `wait_test.go:443` with `DeathCause, APIError = "", ""; want "api-error", "overloaded"`.
  I restored the guard, and `git diff` showed only the intended changes before the commit.
- **F2** (commits `b560dbf6f` and the help-text commit after it): `lym shuttle run` prints `deathCause` beside `apiError` when `Result.DeathCause` is non-empty.
  The run help now says a run that died after an API-error stall ends `died` with `apiError` beside `deathCause api-error`.
  The sentence in `_lym/landing/summary.md` is replaced as the review proposes.
  `lym loom validate-description` accepted it.
  The `deathCause` key has no test of its own; the fork lenses rated that below the bar.
- **F3** (commit `b560dbf6f`, same group as F2 through `summary.md`): `**Blast radius:** shuttle` in `_lym/landing/summary.md`; the validator accepted it.
  The `summary.md` edits sit under `_lym` and are not committed by this round.

Gate: `lym gate test ./internal/shuttlecli` passed; the `TestRun_Wait_Classification` filter passed before the red-check break.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `deathCause` key has no test and the run help did not mention a died run's `apiError` — help text fixed; the missing key test is below the rubric's bar, left as is.
- fix-proposal: LOW, no test for the `deathCause` key — same as above, no change.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
