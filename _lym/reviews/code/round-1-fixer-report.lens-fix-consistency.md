```yaml
lens: fix-consistency
outcome: reported
```

One LOW finding; everything else the change set touches agrees with its surroundings.

**LOW: stale field comment in `internal/dobbyengine/triage.go`, `TriageTick.BugNotes`**
- The comment still says "BugNotes holds the bug notes the board held at the tick."
- `recordedBugNotes` now also keeps the slug of a note whose level did not read (`LevelUnread`) when the previous tick held it, so the field can name a note that was no bug note at this tick.
- Evidence: `recordedBugNotes` in `triage.go`, and the `chainBelow` check in `advanceTriage`, which relies on that keep.
- A reader taking the comment at face value would misjudge why `chainBelow` skips such a note.

Checked and consistent:
- The only caller of `intakeStep` besides `tick` is the test harness, which now records the tick too.
- No other file references the removed `bugLabel` or `TestReadIntakeOutcomes`.
- `doc.go` and `summary.md` agree with `advanceTriage` on the triage-only chain rule.
- The summary's tests list matches the tests that remain.
- The `intakeReads` comment and the `stepFailed` step texts match what `tick` now logs.

Throwaway repositories created: none.

Tool calls (1):
1. `grep` across `.go` and `.md` files for `intakeStep(`, the old step text, `TestReadIntakeOutcomes`, `bugLabel`, and `LastTick`: to find twins and other callers outside the files in my context.
