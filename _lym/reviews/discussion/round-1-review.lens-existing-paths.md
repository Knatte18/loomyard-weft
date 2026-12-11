```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that each decision's state meets.

**Paths traced, per decision**

- D1, the `stop.Friction` read in `sheddriver` `finishDone` (drive.go:982): **survives**. A stub that always returns `skipped` never triggers the "friction failed" hand-back.
- D1, `reportengine.readHaltNotes` (stops.go:96-130): **survives**. It reads the archive siblings and then the live directory. With no archiving, every halt note stays in the live directory, and that directory is still read.
- D1, the first-seed note clear and the bootstrap commit of the friction directory (sharedbootstrap.go:190-215): **survives**. The live directory is untouched by the copy.
- D1, the preflight run-state exemptions (preflight.go:31-37): **survives**. The live and archive paths stay exempt, and no new archive is created.
- D2, the hand-off mark against `ClearRunMarkers`: **breaks**. The mark is cleared only at a fresh seed (arm.go:896). `shedengine.Goto` appends to the history and clears no marker (goto.go:168, 305). So after a goto back to `Run-Shed`, the re-run child's new notes are never handed on. Finding 3.
- D2, the hand-off placed against the land lock in `Call` (land.go:197-216): **unclear**. `acquireLandLock` runs before anything else, so a "first step, before the prime pull" waits for the friction lock while it holds the hub's land lock. The handler owns the lock bound, so this is not reported again here.
- D4, settling the step from another dobby: **breaks**. `runnerAgentShuttle` is bound to its own worktree (dobbyagents.go:62-104). `FindRun` searches only that worktree's run directories (rundir.go:386). `StopStrand` then falls back to `removeStrandIfPresent` on its own reed, which returns nil for an untracked guid (stop.go:180-189, 287-295). Finding 1.
- D4, the starter's usage-limit wait read from another dobby: **breaks**. `UsageLimitWaitWithin` errors (usagelimitwait.go:219-229), and `agentDeadline` keeps the bare deadline (tidy.go:53-60). Finding 1.
- D4, `exitWorktreeGone` when a beam's worktree is removed (loop.go:722-748): **breaks**. It stops only the kept tidy and describer agents, so a reflection agent that beam's dobby started is neither stopped nor named. Its attempt directory and report go with the worktree. The record the agent left can then settle only through the deadline path, and that stop is the no-op above. Finding 2.
- D6, the full-pass reopen: **survives, given the predicate**. Dobby passes never set `--no-reopen` (passes.go:528, starts.go:701). Every full pass at `Land` or `Worktree-Teardown` runs `reopenWindow`, which reopens whenever no client is attached (arm.go:939-950). After a detach no client is attached, so the predicate is load-bearing.
- D6, the predicate's "`Close-Window` is in its history" against goto: **breaks**. `Goto` appends to the history and never removes from it. A goto back to `Run-Shed` or earlier still reads as closed, so the window is never reopened while agents work again. Finding 4.
- D6, the window opening in `lym machine start` (start.go:368-409): **does not apply**. It opens windows only for the prime and beam worktrees it started, never for a task pair. Finding 5.
- D6, the clients the detach covers: **unverified**. The probe lists `switch-client` among the optional subcommands the bindings use (probe.go optionalSubcommands). An operator client switched into the task session would count among the clients. I did not trace the bindings, so this is low confidence. Finding 6.

**Findings**

1. **BLOCKING · design · D4** (decision-record.md:73-75, 90). A dobby other than the starter cannot settle the reflection, yet the record says "the next tick of any dobby on the machine settles it".
   - Its `StopStrand` finds no run record in its own worktree and silently does nothing. Its deadline read errors, so the usage-limit extension is lost.
   - With the starter still alive, the settler sees the deadline pass early, "stops" the strand without effect, clears the record and starts a second agent over the same notes. That breaks the one-in-flight bound and can file each issue twice.
   - Evidence: beamcli/dobbyagents.go:62-104; shuttleengine/rundir.go:386-388; shuttleengine/stop.go:180-189, 287-295; shuttleengine/usagelimitwait.go:219-229; dobbyengine/tidy.go:53-60.
2. **MEDIUM · design · D4** (decision-record.md:77, 89-90). When a beam's worktree goes away, `exitWorktreeGone` stops only the tidy and describer agents.
   - A reflection that beam's dobby started is left running unnamed.
   - Its attempt directory, the report path the record names, is deleted with the worktree, so the record can only time out.
   - The record says nothing about the attempt directory living under a worktree that can go away.
   - Evidence: dobbyengine/loop.go:722-748.
3. **MEDIUM · design · D2** (decision-record.md:49, 53). The hand-off mark lives until a fresh seed only, and goto keeps it.
   - After `lym batten goto &lt;slug&gt; --to Run-Shed`, or any earlier row, after a hand-off, the re-run child's new notes are never handed on.
   - The Bound names only a mark lost or cleared, which causes a second hand-off. It does not name this missed one.
   - Evidence: battencli/arm.go:896; battenshed/rownotice.go:30-35; shedengine/goto.go:168, 305.
4. **MEDIUM · design · D6** (decision-record.md:112). The predicate's history disjunct reads a run sent back by goto to `Run-Shed` or earlier as closed.
   - Goto appends to the history and never truncates it, so `reopenWindow` opens no window while agents run again.
   - Today's `pastOpenWindow` uses the same shape, but for `Open-Window` it is harmless.
   - Evidence: shedengine/goto.go:168, 305; battencli/arm.go:939-976.
5. **LOW · consistency · D6** (decision-record.md:113). `lym machine start`'s window opening never opens a task run's window.
   - It opens windows only for the prime and beam worktrees it started.
   - Having it read the predicate guards nothing, and the claim misstates the existing path.
   - Evidence: machinecli/start.go:368-409; machinecli/doc.go:37-38.
6. **LOW · design · D6** (decision-record.md:108, 115). "Every client attached to the task worktree's reed session" may include an operator's client that switched into that session through reed's bindings.
   - Detaching it would close the operator's own terminal, which the Bound does not state.
   - Evidence: reedengine/probe.go optionalSubcommands (`switch-client`). Bindings not traced.

**Tool calls**

1. Grep for the readers of the friction archive and live directory and for run-marker clears: the manifest lacked the readers of the state D1 and D2 change.
2. reportengine/stops.go, the sharedbootstrap friction commit and the preflight exemptions: needed to check that the halt-note read and bootstrap survive the absence of archives.
3. Grep for the detach marker, the `"friction"` envelope readers and the `ClientAttached` callers: one hop to the readers of the D1 envelope key and the D6 client check.
4. sheddriver driverules.go and drive.go friction use, and the callers that pass `--no-reopen`: needed to see whether dobby passes reopen windows.
5. The dobby's `SpawnPass` call sites and the driver's `finishDone`: confirmed that full passes never pass `--no-reopen` and that a skipped friction status is harmless.

I created no throwaway repositories.
