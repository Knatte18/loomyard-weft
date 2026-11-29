---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The row makes the first send fail through a busy session that waits out the whole send-ready window, so that attempt types nothing and one line is typed, not two. It asserts the line's elapsed time, 30s after the attempt ended, which also fails with the spacing check removed, with typed set on a failed send, and with the spacing counted from the attempt's start."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The reset keys on the parent's notice having gone out, with warnedFor set there, not on the line having landed. Keyed on typed, a deadline moved out while the session still refused the line would leave the parent's notice naming the old time with no second one."
  - id: F6
    disposition: fixed-differently
    reason: "The text is a sentence of its own after the list, since a clause after the edit-loop line would split the list from its interactive-run clause. It does not say the parent is notified once, because F5 makes a far-moved deadline warn again."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- `internal/shuttleengine/deadline.go`:
  - F1: `lastTry` is set from the run clock after `sendWithin` returns, on both paths.
  - F4: the typed line names a clock time instead of a duration.
    The time is `now` plus the difference that stops the run, not the wall reading of `run.deadline` (self-check).
  - F5: `deadlineWatch` gains `warnedFor`, and a deadline moved out past it by more than the lead resets the watch (fixed differently, see above).
- `internal/shuttleengine/deadline_test.go` (F2, F3, F5, F7, F8):
  - New rows: a busy session, a pause that lifts, a deadline moved out after and before the line lands, an empty `LimitKey`, and a failing notifier.
  - `typedPaneReed` replaces the scripted captures, which could not confirm a second send.
  - The engine is now `idleEngine`: the previous one had no idle-session reading, so a busy send failed at once instead of waiting.
  - The rows assert the elapsed time of every notice and typed line.
  - F2, fixed differently: see above.
  - F3 uses the package's `coverHub` pause fixture.
- `internal/shuttleengine/doc.go`, `internal/darnengine/doc.go`, `internal/darnengine/template.yaml`: say that a far-moved deadline is warned about again (F5).
- `docs/overview.md` (F6).
- `_lym/landing/summary.md`: the clock time, the retry spacing, the second warning and the new test rows.
  `lym loom validate-description` reports no finding.

The gate passed on `shuttleengine`, `darnengine`, `seatengine` and `configreg` after the last edit.
No test row was run against a reintroduced defect.
No row covers the stop time after a machine sleep on the real clock, since the fake clock has no monotonic reading.

## Self-check

- fix-code-correctness, MEDIUM, the typed clock time can lie before the real stop after a machine sleep: fixed as proposed.
- fix-consistency, LOW, `template.yaml` comment still says one notice: fixed as proposed.
- fix-consistency, LOW, `docs/overview.md` "that lead" has no antecedent: fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set, LOW, `template.yaml` comment still says one notice: fixed, merged with the fix-consistency finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
