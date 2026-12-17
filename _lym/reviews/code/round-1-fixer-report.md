---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Applied as proposed, except that a judge that never started and ended api-error wraps ErrAgentDied, not ErrNotStarted. The proposed change let a rejected model on a skill-load turn class as a transient agent start and be re-stepped."
  - id: F8
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The description names the multi-seat rows, not the seat-table rows, as halting transiently. The landing fixer and fix review also run seat tables and read the end as a session with no report, which the description now says."
---

# Code review, round 1: fixer report

## What changed

Commits: `83c39ec43` (F1-F7, F10, F11), `18672ae4f` (F8), `82daef7a3` (self-check).
F12 is in `_lym/landing/summary.md`, which `lym loom validate-description` accepts.

- F1: an uncleared stall's `api-error` end carries `DeathCause`.
  The multi-seat, burler and Webster producers map it through `shuttleengine.EndedOnAPIErrorStall`.
  `burlerengine.Half` carries `APIError` and `DeathCause`.
- F2-F6, F10: `apierrorretry.go`.
  The re-send is recorded in `RunState.APIErrorResend`, and the end condition compares turn-end offsets so a later wait does not end the run on reading it.
- F7: the judge takes the died branch for `api-error`.
- F11: the three comments.
- The Master error types moved to `internal/websterengine/mastererrors.go`, to keep `runlevel.go` under its line ratchet.
  Its ratchet entry in `cmd/lym/filelength_test.go` is lowered.

### Red checks

Each was run through `lym gate test --tier 0` with the code broken, failed as listed, and was restored.

- `TestWait_APIErrorRetry`:
  the new-stall row ended with error `late` after one re-send (F2);
  the never-landing row timed out (F3);
  the pause row ended after 31m, not 40m (F4);
  the outputs-on-disk row typed a line (F6);
  the later-wait row typed a line and lasted 20m (F10);
  the stall rows read an empty death cause (F1);
  the pause-over-a-later-wait row ended after 21m, not 26m (self-check).
- `TestMultiLLMProducer_MapsTheLeadResult`, `TestMultiLLMProducer_MapsAWriterThatEndedTheStep`, `TestRun_MasterEndedEarly`, `TestBurlerReviewProducer_Call_ProbeAndResume`, `TestBurlerReviewProducer_Call_FailureExits`, `TestBurlerFixProducer_Call_FailureExits`: the stall rows read the outcome as unrecognized.
  The two-stalls rows and the fork-count row also failed with `wrapAPIErrorStall` returning its input.
- `TestBurlerFixProducer_Call_ProbeAndResume`: the resumed-stall row read the outcome as unrecognized.
- `TestBouncer_JudgeCall_ADiedJudgeIsAnInfrastructureFailure`: the stall row degraded to Stuck, and the rejected-model row wrapped the never-ready error.
- `TestEngine_Review_Outcomes`: the stall row read an empty death cause.

F5 adds no test; the existing usage-limit row covers the moved reading.

## Self-check

- fix-code-correctness, MEDIUM, a not-started `api-error` judge classed as a transient start: fixed.
- fix-code-correctness, LOW, a restored excluded time hides a later pause: fixed.
- fix-code-correctness, LOW, a replayed error timed by its read: fixed, using the signal's stamp where it has one; no test.
- fix-code-consistency, MEDIUM, the same judge case: fixed.
- fix-code-consistency, LOW, sentinel and class comments said the agent died: fixed.
- fix-code-consistency, LOW, the description's tests section: fixed.
- fix-proposal, MEDIUM, landing rows do not halt transiently: fixed differently.
  The description is corrected; those rows read the end as they read a died session.
- fix-proposal, LOW, a failed login is marked as a stall: disputed.
- fix-proposal, LOW, the restored excluded time: fixed, the same change as above.
- fix-proposal, LOW, the usage limit is read on every tick past the bound: fixed, a true answer is kept; no test.

fix-code-consistency also left one set unchecked: whether a gated brokered run keeps `DeathCause`.
It was not checked here either.

## Disputed

No review finding.

One self-check finding, fix-proposal's failed login, ground `every fix worse`:
leaving `DeathCause` empty would halt the row on an unrecognized outcome,
while a death in the same stall already classes as transient, since any API-error turn end sets that cause (`internal/shuttleengine/sessionstate.go:188`).

## Deferred

None.

## Rulings

None.
