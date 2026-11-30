```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`spawn(slug)` became `spawn(run RunView)`.** The only caller is `drivePasses` (`internal/dobbyengine/passes.go:271`), and the diff updates it. Covered.
2. **New `flight` fields (`historyLen`, `producer`, `ended`, `result`).** Three sites build a flight:
   - `spawn` (`passes.go:438`) sets the new fields. Covered.
   - `resumeParkedRuns` (`parked.go:147`) sets them. Covered.
   - `startFirstPass` (`starts.go:390`) leaves them zero. The field doc names a first pass as zero, so this matches. Covered.
   - The map is also set up at `loop.go:253`, which needs nothing new.
3. **`collectExits` now reads exits already received and fills `d.exitsRead`.** Its one caller is `drivePasses` (`passes.go:231`). The one reader of `exitsRead` is `triggerFor` (`passes.go:411`), and the field is documented at `loop.go:448`. Covered.
4. **New `passTrigger.Advanced` in `planPass`.** The doc of `planPass` (`passes.go:171`), the package doc (`doc.go:73-76`) and the `TestPlanPass` rows plus its triggers map are all updated. Covered.
5. **`sleep` wakes on a pass exit, through the new `awaitWake`.** Updated: the `sleep` doc (`loop.go:833-837`), the `wakeFloor` doc (`loop.go:26`, still accurate), `PATTERN-daemon-wakeups.md` (dobby entry) and the `daemonwakeups_test.go` declared list (`loop.go` is listed at line 31; no sub-second literal was added). `docs/overview.md` (lines 886, 1801, 1966) says nothing about when the loop wakes, so nothing there contradicts the change. No batten comment describes dobby's pass timing. One item is not covered: the `nextWait` doc, finding 2.
6. **Behaviour change in the pause-lift sequence** (a continue pass now comes on the tick that reads the lift pass's exit). The assertion in `TestDrivePasses_PauseLiftResumesTheHandBack` is moved and tightened, not loosened, so no `Loosened-Check:` trailer is needed. Covered.
7. **Commit messages and departures.** No commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. The Root-Cause question is finding 1.
8. **Declared PATTERN changes.** The directive declares none, and the `PATTERN.md` one-liner for `PATTERN-daemon-wakeups` still holds. Nothing to land.

**Findings**

1. **MEDIUM, class `consistency`, location: commit messages of `0ee28b778..HEAD`.** The amended board entry reports a defect ("## Seen", "## Cause": idle gaps because nothing wakes dobby after a pass exits) and asks for its fix. No commit in the range (`cea3add51`, `a99194026`, `d20efbfb7`) carries a `Root-Cause:` trailer, which the rubric requires for a bug fix judged against a decision record alone.
   - Evidence: `_lym/discussion/decision-record.md:20-36`, and the `git log` output over the range.
2. **NIT, class `consistency`, location: `internal/dobbyengine/loop.go:902-904`.** `nextWait`'s doc still speaks of "an event" coming. Its caller now passes `sleep`'s result, which also reports a pass-exit wake (`loop.go:691`, `loop.go:834`). The doc should say "a wake" (an event or a pass exit) so the reset to the probe interval on an exit wake is stated.
   - Evidence: `loop.go:686`, `loop.go:691`, `loop.go:834`, `loop.go:903-904`.

**Tool calls**

1. grep for `d.spawn(` and `flight{` across `internal/`, docs mentioning the probe tick, and the `daemonwakeups_test` list: callers and constructors outside my context.
2. grep in `docs/overview.md` and the specs for dobby pass-timing wording: docs not yet read.
3. grep in `docs/overview.md` for dobby tick, wake and pass lines: to confirm no stale description.
4. grep in the batten and beam packages for "next probe" and "probe tick" wording: comments one hop out.
5. grep in `doc.go` for event, wake and timer wording: the package-doc sections outside the span read.
6. grep in `loop.go` and `deps.go` for event, `wakeFloor` and `idleCeiling` docs: wake descriptions outside the diff.
