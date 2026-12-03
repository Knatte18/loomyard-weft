---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

## Changes

Commit `b19d98e74` fixes all three findings, since they share `internal/driftengine/verify.go`.

- **F1:** `runAgent` now records the end of a judge that returned a non-Done outcome without error, through the new `recordJudgeEnded`.
  It probes the chair and, when none is live, writes `SessionMark.EndedAt` (`ended_at`, new in `records.go`).
  `changeTime` ends the window at `EndedAt` when no guard halt time exists, and words a file modified more than a second after it as modified after the judge session ended, so by another process.
  A clean re-check in `recordGuardHalt` clears `EndedAt`, as does the snapshot retake.
  New row `AJudgeThatEndedWithoutRulingsDatesALaterChangeAsAnotherProcesss` in `TestDriftVerify`.
- **F2:** `changedSince` reads `now` before `snapshot.Changes`.
- **F3:** `resumeJudgeSession`'s retake closure sets `CheckedAt` to now and clears `GuardHalt` and `EndedAt`; the doc comment says the retake starts a new window.
  The row `a snapshot gone while the judge ran stops, and the next entry takes a new one` asserts the mark at the resumed arrival.
  `doc.go` says a judge that ends with no rulings and no live chair ends its window.

Red-check, run through `lym gate test ./internal/driftengine -- -run TestDriftVerify` with the F1 write of `EndedAt` and the F3 closure line removed:

- `AJudgeThatEndedWithoutRulingsDatesALaterChangeAsAnotherProcesss` failed: no end was recorded, so the first call's assertion failed.
- The F3 assertion in `a snapshot gone while the judge ran stops, and the next entry takes a new one` failed: `CheckedAt` was empty at the resumed arrival.
- Both breaks were restored, and `git diff` was empty before the next step.

F2 has no test of its own: the fixture's clock is fixed per call, so a row cannot tell the two reads apart.

Commit `cd5eb8cb0` applies the self-check's findings.

A later commit repairs the gate's findings: three comments in `records.go` and `verify.go` that wrapped mid-sentence are rewritten one sentence per line.

## Disputed

None.

## Deferred

None.

## Self-check

- fix-code-correctness, MEDIUM: `recordJudgeEnded` errored over records that differ from their commit, aborting the pass instead of ending Stuck. Fixed: it reads the records first and writes nothing on a mismatch, as `recordGuardHalt` does.
- fix-code-correctness, LOW: a probe error after a non-Done judge now fails the pass. Fixed as is: `settleOpenSession` treats the same probe error the same way. Disposition: fixed differently, nothing changed, since the behavior is consistent.
- fix-consistency, LOW: the new `doc.go` line ran past 120 characters. Fixed by breaking it at the comma.
- fix-consistency, LOW: the `CheckedAt` comment omitted the snapshot retake. Fixed.
- fix-consistency, LOW: the `runAgent` doc omitted the recorded end. Fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

No fork returned without a report.

## Rulings

None.
