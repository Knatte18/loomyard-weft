---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `d16b37572`: deleted `testdata/usageendpoint/both-windows.json` and its `source.yaml` entry.
  `TestParseUsageAnswer_RecordedAnswers` keeps the `five-hour-not-started.json` row alone, and its two hand-set reset locals are gone.
  `TestClaude_SelfTakenReading` serves `five-hour-not-started.json`, and its `taken` record holds the stored five-hour window as it stands plus the live seven-day window.
- Red-check: `TestClaude_SelfTakenReading`.
  With the `writeUsage` call in `refreshStaleReading` (`selfreading.go`) replaced by a never-true condition, `AReservationTakesAStaleReadingAfresh` and `AnAdmissionTakesAStaleReadingAfresh` failed at `selfreading_test.go:190`.
  The line was restored and `git diff` showed only the intended changes.
- Gate: `lym gate test ./internal/shuttleengine/claudeengine` passed on tier0 (1163 passed, 0 failed); `lym loom lint-comments` was clean.
- F2 is a `decision`-class finding held by the parent and is left out.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, MEDIUM: no test reads a started `five_hour` window from an answer, so deleting the `five_hour` entry in `parseUsageAnswer` passes every test.
  Disposition: not fixed, noted below.
  The review's `fix` accepted this cost ("no recording then holds a started five_hour window").
  Closing it needs a recording of an account whose five-hour window has started, and a hand-built one is the invented content F1 forbids.

## Disputed

None.

## Deferred

The fix-proposal fork's MEDIUM above has no finding id.
It is closed by a live recording of an account whose five-hour window has started, taken with `TestUsageEndpoint_Contract`'s `LYM_USAGE_ENDPOINT_RECORD` on the operator's machine; the fixer cannot run it.

## Rulings

None.
