```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran a concrete case through each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and whether it is correct**

- `severeHalts` (severe.go:112):
  - A state read or config load fails: it returns and memory is kept. Correct.
  - A listed run whose level reads false: `next` is empty and the memory is wiped. Correct only for a real `false`. See F1.
  - A run that leaves the running listing, such as a hold that leaves batten `paused`: the cleanup at :154 wipes its memory. Wrong, see F1.
- `Level` seam (dobbydeps.go:1014) when the read fails: `autonomyReadFailed` returns `AutonomyOff` with a nil error. The memory is wiped and the `|level` error branch can never run. Wrong, see F1.
- `severeRun` (severe.go:168):
  - ReadChild fails: memory kept. Correct.
  - ReadChild reports not found: returns an empty `SevereState{}` at :176 and the memory is wiped. See F1.
  - Pause read fails: memory kept. Correct.
  - Halt key reads empty because `childHalt` could not read the stop record: the halt's post is filtered out of `next.Posts`. See F1.
  - Slack post fails: no record is kept, and the next tick tries again. Correct, but it logs a Warn on every tick.
- `readStall` (severe.go:217):
  - Covered by a pause: returns nil. Correct.
  - Halt with `settle: orch`, same key recorded: carried over. Correct.
  - Halt seen fresh after memory was lost: `Since` comes from `child.Modified`, the old halt time, so the chase is due at once. See F1.
  - Driver liveness read fails: returns recorded with ok false, so memory is kept. Correct.
  - Driver revived and dead again at the same row between two probe ticks: it matches on row alone, so the old key and the old `ChasedAt` carry over. See F4.
- `chaseStall` (severe.go:257):
  - Before the interval: nothing sent. Correct.
  - Orch post fails: `ChasedAt` stays zero and the next tick retries. Correct, but with no orch strand recorded it fails forever. See F3.
  - Full level, Slack post succeeds, button off, Orch fails: `PostedAt` is set and the orch line is never retried. See F2.
  - Reach read fails: the line goes to the orch. Correct, as its doc says.
- `chaseLine` and `decisionAfter`: a nil seam reads none, and a read failure reads none, logged once per episode. Correct.
- `severeHaltLine` and `stallPostLine` with an empty `Error`: no `waiting` clause. Correct.
- `warnSlackReach` (severe.go:349):
  - Button off on two ticks: one warning. Correct.
  - Cleared and returned: a second warning. Correct.
  - No run autonomous between two episodes: it returns before clearing `warned`, so the next episode gets no warning. See F5.
  - Notice fails: retried. Correct.
- `saveSevere` and `saveSlackReachWarned`: a read-modify-write of their own fields only. Correct.
- `sameSevere`: posts and the stall are compared field by field. Correct.
- `openSeverePosts`, `remindOfWaits` and `remindOfSeverePosts`:
  - Reminder memory of ended posts is pruned before the presence read. Correct.
  - A presence other than away clears it. Correct.
  - A failed post logs a Warn and is retried. Correct.
- `childHalt` (dobbynotice.go):
  - Running child, closed record, mismatched stop key, out-of-range index: none. Correct.
  - Index nil: the record's facts. Correct.
  - Unreadable record: none, which then wipes the post in the dobby. See F1.
- `LoadConfig` with `halt_chase_min` 0: refused, naming the key. Correct.
- `severeHaltHeader`:
  - Keyless form `[operator] severe halt task: x`: the key reads empty. Correct.
  - Keyed lym line: slug and key both read. Correct.
  - Halt keys from `HaltKey` hold no `:`. Correct.
- `operatorMentions.due`, `record` and `window`:
  - No operator configured: no mention. Correct.
  - Window 0: every post mentions. Correct.
  - A failed post: no mention recorded. Correct.
- `postMessages` mention branch: `postTo` does no splitting, so the prefix sits on the single post. Correct.

**Findings**

- **F1. BLOCKING, design.** Location: `internal/dobbyengine/severe.go:154` (cleanup loop), also :133, :176 and `internal/beamcli/dobbydeps.go:1014`.
  - Summary: the severe memory is wiped whenever a run drops out of the running listing or reads empty, so the same halt is posted and chased again once it reappears. This happens when:
    - a hold or pause leaves batten `paused`, so `run.State != runStateRunning` and the cleanup writes an empty state;
    - the autonomy read fails, which `Level` turns into `AutonomyOff` with a nil error;
    - ReadChild reports not found;
    - `childHalt` cannot read the stop record.
  - Effect: once the condition clears, the same `settle: operator` halt key is posted again and mentions the operator again, past the relay's window. A standing `settle: orch` halt is rebuilt with `Since = child.Modified`, the old halt time, so it is chased at once and, under full, posted again one interval later.
  - This breaks two rules of the merged body: D7's "posted once, by its key" and D10's bound "one chase per stall key, and … one severe post per stall key".
  - The test `AHoldAfterTheChaseGetsNoSeverePost` only flips `pause.Covered` while the batten state stays `running`, so it does not reach this path.
  - The `|level` failure branch at severe.go:138–141 is dead code, because the seam never returns an error.
  - Evidence: severe.go:133 and :154–158 (diff lines 320–345), severe.go:176, dobbydeps.go:1014, hubgeom/autonomy.go:72–74, passes.go:21 (`runStatePaused`).
- **F2. MEDIUM, design.** Location: `internal/dobbyengine/severe.go:285`.
  - Summary: under full, while the button is off, a failed send of the stall line to the orch is only logged and never retried. `PostedAt` and the post are already recorded at that point.
  - The relay drops the Slack copy while the button is off, so after one failed orch send the stall reaches no one.
  - The doc of `chaseStall` says "A send that fails is tried again on the next probe tick", and this send contradicts it.
  - Evidence: severe.go:279–287 (diff lines 466–474) and the doc comment at diff lines 439–443.
- **F3. MEDIUM, design.** Location: `internal/dobbyengine/severe.go:264` with `internal/beamcli/dobbydeps.go:1016`.
  - Summary: the chase requires a recorded orch strand, through `requirePosted`. With none recorded, every probe tick fails the chase, `ChasedAt` stays zero, and under full the stall is never posted to Slack.
  - So an absent or never-started orch blocks the very escalation that exists for an orch that does not settle.
  - Each failure also logs `logger.Warn` on every probe tick, with no episode guard.
  - Evidence: dobbydeps.go:129–137 (`requirePosted`) and :1016, severe.go:264–267 (diff lines 451–454).
- **F4. LOW, design.** Location: `internal/dobbyengine/severe.go:242`.
  - Summary: a driver stall is matched across ticks by row alone. If the driver revives and dies again at the same row between two probe ticks, the old key, `Since` and `ChasedAt` carry over, so the new death gets no chase or post of its own.
  - That contradicts the summary's claim that "a revive and a later death at the same row are separate stalls".
  - Evidence: severe.go:242–245 (diff lines 429–432) and the summary's Design decisions.
- **F5. LOW, design.** Location: `internal/dobbyengine/severe.go:350`.
  - Summary: `warnSlackReach` returns before it clears the `SlackReachWarned` latch while no run is autonomous. An episode that ends because autonomy turned off, followed by a new autonomous run with the button still off, gets no warning.
  - The same happens on a Reach read error.
  - D12 asks for a warning "again after the cause cleared and returned".
  - Evidence: severe.go:350–352 and :359–363 (diff lines 537–553).

**Tool calls**

1. grep of severe.go, dobbydeps.go and outbound.go: line numbers at HEAD and whether `postTo` splits a post. My context held only the diff's offsets.
2. grep of battenshed, battencli and runnotice.go for `StatePaused`: whether a hold leaves batten `paused`. My context lacked that mapping.
3. Read of innerrun.go:520–585 and dobbyreads.go:296–310: how a child halt maps onto batten's state. My context lacked it.
