```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function and branch, the case run and the result**

- `runNotices`, the map resets: a probe tick where `ReadState` fails. All three maps come back empty, and `knockOffs` reads the same record. If that read also fails, no stall is judged. If it succeeds, the overrun stall is judged as "not at work" with no reading. A stall opened that way is dropped on the next at-work tick before `beam.halt_chase_min` passes, so it is never chased. Correct in effect.
- `runNotice`, a `ReadChild` error: `unreadQuiet` is set, so `readRunningStalls` keeps the recorded overrun stall unchased. Correct.
- `runNotice` with `found=false`, and `noticeCondition` with a child that is not running: neither map is set, and `knockOffRun` calls `readRunningStalls` only for a running child. Correct, apart from a transition race between the two child reads.
- `noticeCondition` with `pause.Covered`: `knockOffRun` holds the run's stalls instead. Correct.
- `noticeCondition` with the driver dead, or inside `driverStartGrace`: it returns before `Agents` is called, so `atWork=false` and `unreadQuiet` stays unset. The overrun stall is then decided as "not at work" without reading the live wait or the sessions. Not handled; finding 3.
- `noticeCondition` with an `Agents` error or a `NewestAgentEnd` error: `unreadQuiet` is set and the overrun stall is kept. Correct.
- `judgeAgents` with no runs and `waitLive=true`: `atWork=true`, and no quiet finding, since quiet also needs `!waitLive`. Correct.
- `judgeAgents` with runs where one has `SessionState="busy"` and `SessionCause="background"`: `atWork=true`. The doc comments say "mid-turn", but `shuttleengine.SessionState.RunningTurn` says a background busy is not a running turn. A busy state can also stay set for a dead or hung session; finding 2.
- `judgeAgents` with runs where none is busy and `waitLive=false`: `atWork=false`. Correct.
- `readRunningStalls`, the `unreadQuiet` branch: with a recorded overrun stall, `keep` lifts it and marks the kind unread, so it is not chased that tick. With none recorded, nothing is kept. Correct.
- `readRunningStalls` with `atWorkRuns[slug]` true and an overrun stall already recorded, possibly chased: the code calls neither `add` nor `keep`. The recorded stall, including its `ChasedAt`, leaves `next.Stalls`. Wrong; finding 1.
- `readRunningStalls` with `stood >= bound` and not at work: `add` carries the stall over by key. Correct.

**Findings**

1. **BLOCKING, design**, `internal/dobbyengine/runstall.go:188-197`. A recorded row-overrun stall, chased already or not, is dropped on any probe tick that finds the run at work. On the next tick that finds no work, `add` finds no recorded stall with key `overrun-<row>-<len>`, so it opens a new stall with `Since: now` and `ChasedAt` zero. That stall is chased again `beam.halt_chase_min` later.
   - Under full autonomy this loops: chase, piecer nudge, the agent turns busy, the stall drops, the turn ends with no progress, the stall reopens and is chased again with another piecer. It repeats while the row stands.
   - This breaks the invariant `liftStall` states: "One already chased stays held, so a stall gets one chase and at most one knock-off post" (`knockoff.go:456-464`). It also brings back the agent spend the board entry wants removed.
   - Evidence: `runstall.go:188-197` has no `keep(stallKindOverrun)` on the at-work branch. `add` carries a stall over only by matching `recorded.Stalls` (`runstall.go:162-171`). `chaseStall` chases any stall whose `ChasedAt` is zero (`knockoff.go:619-635`). `offerPiecer` dedupes only against a piecer still in flight (`piecer.go:248`).
   - Fix: on an at-work tick, carry the recorded overrun stall over instead of dropping it, kept and unchased, so its `ChasedAt` survives.

2. **MEDIUM, design**, `internal/dobbyengine/runnotice.go:376`. Any `SessionState == busy` counts as work, the background cause included. A busy state can stay set for a session that is dead or hung.
   - `SessionFold.settle` changes nothing on an unproven liveness (`sessionstate.go:295-312`). An engine with no `SessionProber`, or one that cannot prove its process, therefore keeps a session that died mid-turn reading `busy/turn` indefinitely (`sessionread.go:174-177`). A background task that never ends keeps `busy/background` too.
   - While the quiet window is above zero, the idle stall still catches such a run, because quiet ignores the session state. With `RunNotices.Quiet = 0`, a supported setting that `AZeroQuietWindowSendsNone` pins, the overrun stall is the only chase left for a stuck row, and a stale busy holds it off forever.
   - The doc comments also say "mid-turn" (`runnotice.go:179`, `runstall.go:135`, `doc.go`), while the code also counts a background busy, which `RunningTurn` says is no running turn (`sessionstate.go:63-68`).
   - Fix: either count only `RunningTurn()`, cause turn, and bound it by its `Since` age, or make the docs say "busy, on a turn or on background work" and accept the stale-state gap under a zero quiet window.

3. **LOW, design**, `internal/dobbyengine/runnotice.go:308-317`. When the driver is dead, or still inside `driverStartGrace`, `noticeCondition` returns before reading the agents and the wait. `atWork` is then false and `unreadQuiet` unset, so the overrun stall opens and can be chased while a registered gate process of the run is still live. That is the case the change exists to hold off.
   - Impact is limited: a driver-dead notice or driver stall usually covers it, through `coverStall`, where a stall that is not slowness covers a slowness stall.
   - Fix: treat the paths that skip the work read as unread for the overrun stall, or read the wait before the driver check.

Tool calls:
1. Read `liftStall` in `internal/dobbyengine/knockoff.go` and grepped `ReadSessionStates` for liveness: the context lacked `liftStall`'s body, the one-chase invariant.
2. Grepped `shuttleengine` for where session reads set `Liveness`: needed to know whether a dead session can still read busy.
3. Read `readSessionFacts` in `internal/shuttleengine/sessionread.go:140-184`: confirmed that liveness comes only from an optional `SessionProber` and otherwise stays unproven.

I created no throwaway repository.
