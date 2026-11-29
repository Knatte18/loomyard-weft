---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The judged key is set on the fallback stop without the proposed `d.judged` condition. An arbiter attempt comes only from `arbitrate`, which is reached after `judged` is set, so the condition could never be false there."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The doc is reworded as proposed. The row does not assert an absent `opened` record, since with a directory at the settle path no record can be appended or read back and the assertion could not fail. It asserts instead that the corrupt stop record still stands when the start check runs, which an identity opened before the first step would have overwritten."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed `closes the open stop after the step unless the step refused the attempt` is false for a step that fails to run or returns an envelope that does not decode: `run` returns through `handBackFailure` before `closeStop`. The text says the stop stays open until the step's envelope is read, and then closes unless the envelope refuses the attempt."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed `rebuilding it from the settle records` is false when the status is running, done or cancelled, since `openFoundStop` returns early and the record is later read as empty by `closeStop`, and also when the settle records are unreadable. The Warn says `reading it as empty`."
---

# Fixer report, round 1

## Changes

All findings touch files in common, so they form one group, committed as `25acc4ccd`.

- F1: `handBackRefusedAttempt` hands back at the judged key when the status is unreadable or absent; its doc and Warn say so.
  New row `a refused attempt with the status unreadable` expects `halts_at_row: 0`, the count without history.
- F2: new row `a step that fails to run`.
  The table test is named `TestGoDriver_FailedArbiterAttemptKeepsTheEscalation`, since it now covers more than a refusal.
- F3: `openFoundStop`'s doc reworded; new `TestGoDriver_BrokenHaltStores` row with both stores unreadable.
- F4: new `TestGoDriver_BrokenHaltStores` row with the three seeded settle records.
- F5: `handBackRefusedAttempt`'s doc and the matching `doc.go` sentence limit the kept identity to an unmoved status.
- F6: the comment in `run` and the `doc.go` sentence corrected.
- F7: `Deps.StopRecord`'s doc names the new identity.
- F8: `loadStops`'s Warn reworded.
- `_lym/landing/summary.md` updated to match; `lym loom validate-description` passes.

The self-check's changes are in `f743b87dc`.

The gate then reported comment lines wrapped inside a sentence, in `doc.go`, `drive.go` and `stopidentity_test.go`.
`63d3bfe61` rewrites those comments with one sentence per line, with no change to code.
It rewords the F6 text: a step handed an attempt keeps the open stop until its envelope is read,
and the stop then closes unless the envelope refuses the attempt.

`lym gate test ./internal/sheddriver` passed after each commit's changes: 378 passed, 0 failed, 0 skipped.
The new rows were not run against the unfixed code.

## Self-check

- fix-code-correctness, MEDIUM (F6 wording false for a failed step): fixed as proposed.
- fix-code-correctness, LOW (`doc.go` omits the unreadable-status path): fixed as proposed.
- fix-consistency, LOW (`closeStop`'s doc says it closes before the step): fixed as proposed.
- fix-proposal, MEDIUM (F6 wording, same as above): fixed as proposed.
- fix-affected-set, MEDIUM (F6 wording, same as above): fixed as proposed.
- fix-affected-set, LOW (`doc.go` omits the case with both stores unreadable): fixed as proposed.

The fix-affected-set fork also noted, outside the change set:
when a step handed an attempt fails to run and the status is unreadable too, `handBackFailure` still hands back an empty stop, with no facts.
No finding of this round covers it, and it is unchanged.

## Disputed

None.

## Deferred

None.

## Rulings

None.
