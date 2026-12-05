```yaml
lens: code-correctness
outcome: reported
```

My lens was code-correctness: I ran each function and branch the diff adds or changes with concrete inputs.

**The list**

- `cacheTrimDue` (`internal/dobbyengine/cachetrim.go:43-46`):
  - Zero `LastStart`: due. Correct.
  - Exactly 24h with no landing: due (`>=`). Correct.
  - 7h with no landing: not due. Correct.
  - 7h with `LandedSince`: due. Correct.
  - 2h with `LandedSince`: not due. Correct.
  - A `LastStart` later than now (clock stepped back): `since` is negative, so no trim until the clock passes it. Acceptable edge; no finding.
- `trimBuildCache` (`cachetrim.go:54-85`):
  - Nil seam: returns nil. Correct.
  - Trim in flight, nothing on the channel yet: returns nil and leaves the state alone. Correct.
  - Outcome ready: logged, channel set to nil, then the due check runs. Correct.
  - `ReadState` error: returned, and `stepFailed` logs it. Correct.
  - `UpdateState` error: no trim starts. Correct.
  - Due: the record gets `{LastStart: now}`, which clears `LandedSince`; the goroutine starts; the buffered channel cannot block. Correct.
  - Dobby cancelled mid-trim: ctx is the run ctx, so only `go env` sees the cancel and the walk ignores it. The process then exits and drops the outcome, and the recorded start stands. This matches the doc.
  - Re-exec mid-trim: see finding 1.
- `logCacheTrim` (`cachetrim.go:88-95`): success writes one line; an error writes Warn plus one line. Correct.
- `countLandings`, landing mark (`tidy.go:191`):
  - Baseline pass: returns before the mark is set. Correct.
  - Tidy in flight: returns early, and the landing is marked once it is counted after the tidy. Correct.
  - Fresh landing: the mark is set and stays set (OR). Correct.
  - Landing counted while a trim is in flight: the mark is set after the trim's start was written, so the next trim is due 6h after that start. Correct.
  - Landing counted in the same tick a due trim starts: the mark is overwritten by the start. Acceptable, because the trim runs after that landing.
- `tick`, trim placement (`loop.go:886`):
  - An error from `UpdateState` at the start of the tick, from a scheduling step (`drivePasses`, `tearDownLeftovers`, `settleParkedRuns`, `resumeParkedRuns`, `startReady`), from `clearEveryAccountWait` or from `countLandings` returns before the trim step. See finding 3.
- `stepFailed` wording change (`intake.go:245-251`): the `step` field still names the step. Correct.
- `hubCacheTrim` (`internal/beamcli/dobbyprime.go:65-81`):
  - `LoadConfig` error: wrapped. Correct.
  - Non-go scoper: `Skipped` with a nil error, returned as a `skipped:` line. Correct.
  - Go command missing or cache off: `Skipped`. Correct.
  - Partial removal failure: the counts and the error both come back. Correct.
  - `go env` fails for another reason: `Dir` is empty. See finding 2.
- `hubUpkeepCall` (`dobbyprime.go:49-60`): unchanged logic moved from `dobbydeps.go`. Correct.

**Findings**

1. **MEDIUM, design.** Location: `internal/dobbyengine/loop.go:746-755` with `internal/dobbyengine/cachetrim.go:71-83`.
   - A re-exec onto a changed lym binary can cut a trim in flight short, often within milliseconds of its start.
   - The binary check runs right after the tick that starts the trim. It waits only for a teardown (`if d.teardown == nil`), not for a trim in flight.
   - The start was already recorded with `LandedSince` cleared, so the cut trim counts as done. The landing mark is spent and the next trim waits 6h after a new landing, or 24h.
   - On a hub whose landing changes the lym binary, a trim triggered by a landing is the case most exposed.
   - Evidence: `loop.go:746` ("A re-exec would cut a teardown in flight short… the check waits for it to end"), `cachetrim.go:71-74`, and `CheckBinary: selfexec.New().CheckWith` at `internal/beamcli/dobbydeps.go:482`.
   - Fix direction: hold the binary check while `d.cacheTrim != nil`, as it already does for the teardown. The other option is to record the start only once the trim ends.

2. **LOW, design.** Location: `internal/beamcli/dobbyprime.go:71-79`.
   - When `buildcache.Trim` fails before it finds a directory (`go env GOCACHE` exits non-zero, or ctx is cancelled), the error is reported as "removed 0 entries, 0 MB, from ; build cache trim: go env GOCACHE: …".
   - The log line claims a trim ran on an empty path.
   - Evidence: `buildcache.go` `Trim` returns `report` with `Dir` empty on a locate error; `dobbyprime.go:75-77` prefixes the line anyway.
   - Fix direction: return the bare error when `report.Dir` is empty.

3. **LOW, design.** Location: `internal/dobbyengine/loop.go:883-886`.
   - The trim step sits after every early `return err` in `tick`, including `countLandings`.
   - A persistent landings read failure, such as "this machine's name is unknown" (`dobbydeps.go:1583`), or a repeating scheduling-step error, stops the trim on every tick.
   - That contradicts the doc's "runs on every tick whatever else is held" (`loop.go:810`, `doc.go` "on every tick").
   - Evidence: `loop.go:855-885` (the returns before line 886) and `tidy.go:192-195`.

Tool calls:
1. `logLine`, `logger.Episode` `Fail`/`Recover` and `UpdateState`: needed to trace the logging and state-write paths, which the manifest did not show.
2. The `CheckBinary` seam and its wiring: needed to confirm the re-exec gate in `loop` and what it waits for, beyond the span already read.

No throwaway repositories were created.
