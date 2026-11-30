```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens review of the round-2 decision record.

**Paths traced, per decision**

- D2, `settleFresh`, which today writes the attempt and then renders (call.go:243-264). Survives: once the render moves ahead of the attempt write, `settleExisting` (call.go:140-145) finds no attempt at the key, and the next call spawns fresh. A `Shuttle.Start` failure (call.go:270-273) still leaves an attempt with an empty guid, and D4 covers it.
- D3, `handOver` success path: `ensureTracked`, the `SettleHandOver` record, then `handBack` (drive.go `handOver`). Survives: the stale-build class is kept, and the successor's `ensureTracked` reclassifies it afresh.
- D3, `handOver` failure paths, where the build is unreadable or the record append fails. **Breaks**: see finding 2.
- D4, attempt files. Survives: `handOn` and `conclude` write `envelope.json` (call.go:448, loomengine/arbiter.go:3), so a timed-out or missing arbiter that was handed on carries an envelope, and "no envelope" picks out only an unsettled attempt. A driver that dies between `Start` and `recordStartedArbiter` gets re-attached by the respawned driver through `settleExisting` → `attachAndConclude` with an empty guid (call.go:171-172). The grace covers that gap.
- D5, `classOf` and `decideDrive` at awaiting stops. **Breaks**: see finding 1.
- D5, the declared-wait "row the wait reminders read" through `readWait`. Unclear: `readWait` reads only a running child (waitreminder.go:117), so it never reads a halted run. See finding 4.
- D6, `judgeAgents` quiet condition and the notice's episode keys (runnotice.go:321-371). Survives: D6 reuses the condition and leaves the notice as it is.
- D7, tick order (`severeHalts` at loop.go:766 before `gateHolds` at :770) against the notice's bound (gatehold.go:113-118) and the chase's delay (severe.go:416-423). **Breaks the "one line per hold" promise**: see finding 3.
- D9, chased-key memory against how `severeHalts` and `holdSevere` rebuild the memory (severe.go:193-194, 280-297). The record leaves this unstated: see finding 5.
- D13, existing writers of `bug`-labelled notes. Survives, with an effect the record doesn't spell out: the arbiter's own board notes carry the `bug` label (loomcli/drivewiring.go `arbiterNoteLabel`) and record no issues. Under full, D13 mails them and they pass the author check. That fits the Goal's "every run's filed bug notes".
- D15, existing callers of `IsRunAgentSession` (serveopen.go:47, recordupsert.go:29, board.go:191). Survives, since they stay as they are. `MoveInQueue` already refuses the intake strand (queue.go:124).

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md:80-81` (D5's wait-by-design rule), and the AC D5 row "a planned awaiting relay stop tracked under the empty class is not chased".
   - **Summary:** the only stops that reach the awaiting state are Bouncer review escalations. Every awaiting stop the arbiter does not admit is relayed to the orch with the empty class and no stamp. That covers an escalation cause that "goes to the run's parent" and an unreadable escalation. These are halts the orch must settle with the circling verbs. D5 classes them as waits by design, so neither D5 nor the existing chase ever chases them.
   - **Evidence:**
     - `internal/shedadapters/bouncer.go:1721` is the only `return shedengine.Awaiting`.
     - `internal/arbiterstop/arbiterstop.go:113-122` refuses the escalation (unreadable, not pending, or another cause).
     - `EscalationEligible` (arbiterstop.go:222-226) feeds `facts.EscalationPending` (shedarbiter/seam.go:18-20, sheddriver/drive.go:958-963).
     - `decideDrive` then relays and hands back (driverules.go:299-300), and `classOf` gives `""` (stopidentity.go:58-59).
     - `recordHalt` records nothing for the empty class (stopidentity.go:255-257).

2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md:55` (D3: "hands back as today when … the on-disk build is unreadable").
   - **Summary:** D3 hands the stop to the existing `handOver`. That function's unreadable-build and record-failure paths retrack the stop with `classOf(stop, driveDecision{}, driveFacts{})`. With no facts, an awaiting review escalation reads as class `""`. So the fallback hand-back loses its review-escalation class and its stamp, and D5 then reads it as a wait by design. A silent halt is left exactly where D3 says "as today".
   - **Evidence:** `internal/sheddriver/drive.go` `handOver` (the `OnDiskBuild` error branch and the `AppendSettleRecord` error branch), and stopidentity.go:58-59.

3. **MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md:113-117` (D7).
   - **Summary:** the gate-hold notice posts as soon as a hold passes its bound (gatehold.go:113-118). A chase goes only once the stall has stood `chaseAfter` from its `Since` (severe.go:416-423). D7 gives the gate or verify stall no `Since` and no chase delay. The support log puts the gate kind's chase after `beam.halt_chase_min`. So at the bound the notice goes before any chase line is sent, and the chase follows later: two lines per hold, against D7's "one hold sends one line". The promise holds only if the stall's `Since` is the hold's start and the chase falls due by the bound. The record doesn't state that, though `severeHalts` running before `gateHolds` in a tick (loop.go:766, :770) would allow it.

4. **LOW, consistency.** Location: `_lym/discussion/decision-record.md:86` (D5 declared wait "a row the dobby's wait reminders read as a wait").
   - **Summary:** the wait reminders read a wait only for a running child (waitreminder.go:117). D5 judges halted runs, so read through that path the bullet never holds. Read as the row list instead (PR-Review, Sampler-Session; beamcli/dobbydeps.go:969), it would exempt any unstamped halt at those rows. The record doesn't say which reading it means.

5. **LOW, design.** Location: `_lym/discussion/decision-record.md:152-153` (D9 chased keys kept "until the run's stop key or row moves on").
   - **Summary:** two existing paths rebuild the severe memory from a fixed set of fields:
     - `holdSevere` rebuilds it on every pause from `HeldAt`, `LiftedAt`, `Stalls` and `Posts` (severe.go:280-297).
     - `severeHalts` resets a driven run to `SevereState{}` whenever its level reads off (severe.go:193-194).
   - The record doesn't say whether the chased keys survive a pause, or a level toggling off and on, at an unchanged stop key or row. Its stated lifetime covers only the key moving on.

**Tool calls**

- `grep` over `internal/shedarbiter` and `internal/sheddriver` for the attempt-record fields, `Settle` and `driveActionHandOver`: the manifest didn't cover the arbiter call's attempt and settle path.
- Read `internal/shedarbiter/call.go:128-307`: needed for how an existing attempt at a key is re-read, and for the write order of attempt, prompt, start and strand that D2 and D4 meet.
- Bash, for the dobby tick order in loop.go, the hand-over dispatch in drive.go, the attempt-dir file names in loomengine/arbiter.go and whether `handOn` writes an envelope: none of these were in the manifest.
- `awk` grep of `handOver`, to see whether it stamps the halt: the manifest lacked `handOver`.
- Printed the whole `handOver` body: needed for its failure paths' retracking, which finding 2 rests on.
