```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case step by step.

**Per-function list**

- `shedverbs.writeBeat`
  - Empty path: returns and writes nothing. Correct.
  - `MkdirAll` or `WriteFile` fails: the failure is logged once through the episode and the wait goes on. Correct.
  - A write succeeds after a failure: the episode logs the recovery. Correct.
- `shedverbs.ReadDriverBeat`
  - Missing file: returns not found with a nil error. Correct.
  - Any other stat error: the error is returned. Correct.
  - Existing file: returns its mtime. Correct.
- `runUntilStop`'s first beat:
  - The beat is written before the first loop read, so a waiter that delivers at once (envelope already current) still leaves one beat. Correct.
  - A loop-directory `MkdirAll` failure returns before any beat is written. Correct, nothing is left inconsistent.
- `waitLoopEnvelope`:
  - The beat is written before every look, and waits are capped at `waitPollCeiling` (30s), so a live waiter's beat is never older than about 30s plus one look.
  - With an injected `Sleep` the same holds.
  - A cancelled ctx returns the error, and the beat is left to go stale. Correct.
- `DriverBeatStale` (90s) against the 30s ceiling leaves 3x margin. Correct.
- `battenshed.DriverBeatLive`
  - No beat: not live, nil error. Correct.
  - Beat 89s old: live. Beat 90s old: not live, since the comparison is strict `&lt;`. Correct.
  - Stat error: the error is returned. Correct.
  - Beat mtime ahead of `now` (wall clock stepped back): reads live until `now` catches up. Edge case only; finding 2 below.
- `strandSeenSinceNone`
  - No beat: false. Correct.
  - Beat equal to the marker's mtime: `After` is false, so not seen. Correct.
  - Beat newer than the marker: true. Correct.
  - Marker gone between `readReviveResult` and the stat: true, so the halt reads as having work. Correct and documented.
  - Marker stat fails for another reason: the error is returned. Correct.
- `HaltQuiet`, `none` branch
  - Marker `none` and no beat file: quiet, as before. Correct.
  - Marker `none` and beat 1h older: quiet. Correct, and pinned by the row `ADriverBeatBeforeTheNoStrandFindingLeavesItQuiet`.
  - Marker `none` and beat newer: false. Correct, and pinned by the row `ADriverBeatAfterTheNoStrandFindingUnspendsTheRevive`.
    - This relies on the harness's zero `h.strand` being `ChildDriverNone`. If the zero value were Dead, the marker would record `failed` and the row could not pass, so the row does exercise the `none` path.
  - Marker `ok` or `failed` with a newer beat: the beat is ignored. Correct.
  - An error from `strandSeenSinceNone` is returned, and `childHaltQuiet` logs it and keeps the passes. Correct.
- `reviveDeadDriver`, None branch
  - Marker absent: `none` is written. Correct.
  - Marker `none`: `none` is written again, which re-dates it after any older beat. Correct.
  - Marker `ok` or `failed`: not overwritten, so the attempt stands. Correct.
  - A failed rewrite only warns. The marker keeps its old date, so the halt stays not quiet and the next probe pass retries. That fails safe.
  - Malformed marker (empty result): not rewritten, as before this diff.
- `reviveDeadDriver`, late-strand sequence. I walked marker and beat mtimes across passes:
  1. Pass 1 finds no strand: marker `none` at T0. Quiet.
  2. The strand comes up and its waiter beats at T1 &gt; T0: not quiet, so the next probe tick gives a pass.
     - If that pass sees the strand Live, the default branch writes nothing. The halt stays not quiet and each probe tick gives a pass while the strand lives. That matches a halt that began with a live strand, which has no marker and is never quiet, so it is not a defect against `HaltQuiet`'s contract.
  3. The strand dies and the multiplexer reports Dead: the guard `found &amp;&amp; result != none` falls through, the strand is revived once and the marker records `ok` or `failed`. Later passes do not revive again. Correct, once per episode.
  4. If the strand record is gone instead (None): `none` is rewritten after the beat and the halt goes quiet with no revive. Consistent with how a halt with no strand at its start is handled.
- `childDriving`, beat branch
  - Run lock and Go driver lock both free, beat live: returns `passWatchesNothing`. Correct.
  - Beat stale: false, so the next probe tick gives `passContinue` (`passes.go:231`). Correct.
  - A beat stat error is returned and the unreadable episode keeps the passes. Correct.
  - Path parity: the reader uses `DriverBeat(pair, SelfRunID)`, and `runSegment` resolves `self` to `pair.WorktreeName`. The writer, `loopSpecFor(c.location, c.runID)` in the child worktree, resolves to the same `StepsDir` whether `runID` is `self` or the worktree name. Correct.
- `childHaltQuiet` passes the same pair-side beat path. Correct.
- `loopSpecFor` sets `BeatPath`. Batten's own spec does not go through `loopSpecFor`, so the parent's in-process waiter writes no beat into the child's path. Correct.

**Findings**

1. LOW, design, `internal/battenshed/innerrun_haltquiet.go:144` (`HaltQuiet` `none` branch, together with `reviveDeadDriver`'s Live default branch at line ~191).
   - Once a late strand's beat is newer than a `none` marker and that strand stays Live, no write ever re-dates the marker. Every probe tick then gives the halt a full pass for as long as the strand lives.
   - Before the diff, the same halt stayed quiet after its first pass. The cost is the same as for a halt that began with a live strand, so it matches the documented contract ("like one the halt began with"). I report it only as a cost the diff adds, not as a wrong result.
   - Evidence: `innerrun_haltquiet.go` reviveDeadDriver switch `default: return driverRevival{}`, and `HaltQuiet`'s `seen` early return.
2. NIT, design, `internal/battenshed/innerrun_haltquiet.go:29` (`DriverBeatLive`).
   - A beat whose mtime is ahead of `now` gives a negative `now.Sub(at)`, which reads live. After the wall clock steps back, a dead driver's beat holds off probe passes until the clock passes the beat's mtime plus `DriverBeatStale`, instead of 90s.
   - Evidence: `return now.Sub(at) &lt; shedverbs.DriverBeatStale, nil`.

No other wrong result, swallowed error or inconsistent failure state was found in the changed code. No throwaway repository was created.

Tool calls:
1. Read `innerrun_halted_test.go` lines 845–880 and grepped the `DriverStrand` test seams, to confirm which strand the `HaltQuiet` rows' passes see. The manifest held the rows but not the harness loop.
