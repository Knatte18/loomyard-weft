```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's code paths for correctness, under the code-correctness lens.

**List: each function or branch, the case I ran, correct or not**

- **`template.yaml` default `orch_wake_batched: "lym-settle"` through the class check in `config.go:316-323`.**
  Case: the template default, no layer sets the key. `splitCommaList("lym-settle")` returns `["lym-settle"]`, and `lym-settle` is in `hubevents.BatchableClasses()`, so the config loads without a refusal.
  Correct.
- **`deliversBatched("landing")` in `reportflush.go:54-65`, with the new default.**
  The class is batchable, so the check moves on. `LoadConfig` succeeds, and `splitCommaList` returns `["lym-settle"]`, which holds no `landing`, so it returns false.
  `batchEvent` then returns false, and `settleLandNotices` (`landnotice.go:191-205`) posts through `Deps.Notice` and records the delivery as `wake`.
  The landing notice wakes the orch at once. Correct.
- **The same path when `LoadConfig` fails.**
  It returns false and logs the episode once, so the notice wakes the orch. The diff does not change this path. Correct.
- **The same path when `Deps.Notice` fails.**
  The line stays owed for the next tick, with no event recorded and the memory kept. Behaviour is the same as before the diff, and a run that batched its landing never reached this path. Correct.
- **A hub or worktree that sets `orch_wake_batched: landing,lym-settle` itself.**
  `splitCommaList` holds `landing`, so `batchEvent` records the event as batched and `dropLandNotice` runs. If the append fails, the line posts at once (`reportflush.go:44-49`).
  This matches the exception the new key comments describe. Correct.
- **`deliversBatched("lym-settle")` with the new default.**
  It returns true, so lym settles are still batched. No change from before. Correct.
- **`deliversBatched("hand-back")` for a line that ended without landing, and for a Sketch or empty-landing line.**
  The class is not batchable, so it returns false and the line wakes, whatever the key reads. The default does not affect this. Correct.
- **An empty value (`orch_wake_batched: ""`).**
  `splitCommaList("")` returns nil, nothing is batched, and the validation passes. Unchanged. Correct.
- **`haltsChangesLine` in `autonomyfold.go:156-160`.**
  This is a constant string that `ReinterpretAutonomyTwoLevels` appends to `flagged` (`autonomyfold.go:212`). No logic changed. On a fresh application its content now matches the shipped default, `lym-settle`, and no test asserts its text.
  Correct as code.
- **`config_test.go` row "the template defaults…" in `defaultsWith`.**
  The expected `OrchWakeBatched: "lym-settle"` is a literal and matches `template.yaml:22`. The row fails if the template lists `landing` again.
  Correct.

**Findings:** none under this lens.

No throwaway repositories created.

Tool calls:
1. I read the class validation at `config.go:310-325`, `splitCommaList` at `triagesetting.go:68-76` and `settleLandNotices` with `landNoticeClass` at `landnotice.go:170-215`. My context held only the grep references for these, not their bodies, which the trace needed.
