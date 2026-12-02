```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each changed function and branch on concrete inputs, below.

**Functions and branches, the case run, correct or not**

1. `apiErrorStallBeforeDeath` (`internal/shuttleengine/waitshadow.go:69`)
   - `nil` and `[]` return the zero state and false. Correct.
   - `[busy, stall(api-error,"overloaded"), dead]`, the issue's trace, returns the stall and true. Correct.
   - `[stall, unknown, dead]` skips unknown and dead and returns the stall. Correct.
   - `[busy, stall]`, where the loop saw the death before the fold did, returns the stall. Correct.
   - `[stall, busy, dead]` returns false, because a new turn left the stall. Correct.
   - `[busy, stall(no-output), dead]` returns false. Correct.
   - `[dead]` and `[unknown]` return false once the loop runs out. Correct.
   - The shadow is unavailable when the engine has no parser or the events file is unreadable. `states` is then nil, so false. Correct.
   - A stall whose `Detail` is empty returns the stall with empty text. `diedError` handles that. Correct.
2. `finalize` died branch (`internal/shuttleengine/wait.go:2093-2098`)
   - `outcome=died`, `stopMarked=false`, stall last: `DeathCause` is "api-error" and `APIError` is the stall's text. Correct.
   - `outcome=died`, `stopMarked=true` through `Run.Stop`: no cause is set. Correct, and seats stop through `handle.Stop` (`internal/seatengine/engine.go:394`).
   - `outcome=timeout`, `done` or `api-error`: the branch is skipped. For `endOnAPIError`, `APIError` is later overwritten only on an `OutcomeAPIError` outcome. Correct.
   - `stopped` is read under `recordMu`, so it does not race `Run.Stop`.
   - `run.shadow` is a value field, never nil. Before this diff, `finalize` already read `run.shadow.states` on the same goroutine (the `SessionStates` clone), so the diff adds no new race.
   - Start path through `abandonStartup`: `shadow` is the zero value, `states` is nil, and no cause is set. Correct.
   - The run was stopped through `StopStrand` from another handle: a cause is set. This is wrong; see finding 1.
3. `diedError` (`internal/shedadapters/multillm.go:239`)
   - An empty `DeathCause` returns the bare `ErrAgentDied`, so the old text and the old `errors.Is` behaviour stay. Correct.
   - `DeathCause` set with `APIError=""` gives "… outputs (shuttle: the agent's session stood stalled on an API error)", which wraps both sentinels. Correct.
   - `DeathCause` set with "overloaded" gives the text the test pins. Both `errors.Is` checks hold. Correct.
4. `mapOutcome` chair died: the chair result's `DeathCause` reaches `diedError`. Correct.
5. `writerExit` died or wait-error branch
   - `Outcome=died` with `seat.Result` carrying the cause wraps both sentinels. Correct.
   - `WaitErr!=nil` with a zero `seat.Result` gives the bare `ErrAgentDied`, as before. Correct.
6. `shedtransient.Class`
   - An error that wraps `ErrAgentDiedOnAPIError` returns `agent-api-error`. Correct.
   - The same error after a recent EAGAIN now returns `agent-api-error` instead of `host-resources`. Neither class is `DriverBounded`, so the loop does the same. Correct.
   - An existing mark is still checked first and wins. `ErrFixerFork` is still matched first. Correct.
   - A bare `ErrAgentDied` with no refusal returns "", as before. Correct.

**Findings**

1. **LOW, design**, `internal/shuttleengine/wait.go:2093-2098`. A died run stopped through `StopStrand` from another handle or process can still get `DeathCause` api-error. The shed would then class it transient and re-step it.
   - `finalize` skips the cause only on its own in-memory `run.stopMarked`, which only that handle's `Run.Stop` sets (`internal/shuttleengine/stop.go:60`).
   - `StopStrand` marks the record `stopped` on disk (`internal/shuttleengine/stop.go:183-186`), and `finalize` never consults the record.
   - The seats producer's own stops go through `handle.Stop` (`internal/seatengine/engine.go:394`), so the gap is limited to an outside stop, such as an operator's stop of a seat stalled on an API error.
   - The comment on `DeathCause` claims only "a run its own Stop ended", which the code honours, so the effect is narrow.

No other wrong result, swallowed error or inconsistent failure path was found.

**Tool calls**

1. grep of `internal/seatengine` for how `SeatResult.Result` is filled and how seats are stopped: the context had the struct but not where it is filled or the stop path.
2. Read of `internal/seatengine/engine.go` 375-410 and the `terminal` assignment: to confirm seats stop through `handle.Stop`, which sets `stopMarked`.
3. grep of `runOutcomeStopped` and `StopStrand` in shuttleengine: to see whether a stop from another handle is visible to `finalize`.

I created no throwaway repositories.
