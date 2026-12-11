```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: each bound, guarantee and claim about existing code in the record, attacked with a concrete counterexample.

**Claims attacked**
- D4 Bound, "the next tick of any dobby on the machine settles it": broken (F1).
- D4, the one-in-flight bound for each hub and machine through one friction lock: holds for starts. Broken for settling and timeout once the starter is gone (F1).
- D4 Rationale, "the covered-notes record keeps today's crash-safe settle": broken (F2).
- D4 Bound, a timed-out agent can file again "as a timed-out reflection can today": broken, because retries are unbounded (F3).
- D2, "the dobby holds that lock only for one tick's step": broken, since the wait is unbounded and ignores the pause flag (F4).
- D2 Bound, "one hand-off per run" and its crash behaviour: broken in part (F5).
- D6 Bound, "the verb only detaches clients of one worktree's session": broken in effect (F6).
- D6, "A detached `lym reed attach` exits 0, which the tmux-tier test pins", and the Windows `closeOnExit` claim: unpinned (F7).
- D6, the window-closed predicate under a goto back to an earlier row: broken (F8).
- D6, "`lym machine start`'s window opening read it": broken premise (F9).
- D1 Rationale, a deploy makes in-flight runs resume "under the new code": broken for a live pass or driver (F10).
- D1, the stub keeps every in-flight run resuming and ending: holds. Batten runs one pass per process and shed resumes by the recipe's row names.
- D3, machine-local placement under `PATTERN-owner-machine`: holds.
- D2, the copy leaves `reportengine`'s archive read unchanged: holds.
- D4, "When the report file exists" as the clean condition: holds. The stencil writes the report only after every filing, and a failed `selfreport create` writes none (friction-template-reflection.md Step 4).
- D6 Rationale, the run place frees at the entry's end: not attacked, since the exploration traced it.

**Findings**

F1 — BLOCKING, design, decision-record.md D4 (Bound and "Under the lock")
- **Claim broken:** another dobby can settle a reflection that a different dobby started.
- **Counterexample:** beam dobby A starts the agent, then A's beam ends and its worktree goes, or simply dobby B wins the next tick's lock.
  - B's `runnerAgentShuttle` is bound to B's worktree.
  - `StopStrand` → `FindRun(r.cfg, r.anchorPath, guid)` finds nothing, because run directories are worktree-local (rundir.go:386, 395-397).
  - It then falls back to `removeStrandIfPresent` on B's own reed state. The strand is not tracked there, so the call returns nil without stopping anything (stop.go:287-295).
  - `UsageLimitWaitWithin` fails the same way, so the deadline is never extended (tidy.go:53-58, usagelimitwait.go:219-228).
- **Report and attempt directories:** the report and attempt directories sit under A's `.lym`. With A's worktree gone, the report never "exists", only the deadline path can fire, and the stop silently does nothing.
- **What happens next:** B clears the record and a new reflection starts while A's agent may still be filing, which is two agents in flight and duplicate issues.
- **Precedent in today's code:** existing code stops a gone beam's agents only by the guid kept in that dobby's memory, through the prime's shuttle (loop.go:720-745).

F2 — MEDIUM, design, decision-record.md D4 (start bullet, Rationale)
- **Claim broken:** the record keeps today's crash-safe settle.
- **Why:** the record must name the strand, so it can only be written after `Start` returns. D4 indeed says "a record that cannot be written stops the strand again, as `spawnTidy` does" (tidy.go:315-326).
- **Counterexample:** a dobby crash or re-exec between `Start` returning and the record write leaves an unrecorded agent filing issues. The next tick sees no record and starts a second agent over the same notes, and every issue is filed twice.
- **Today's code:** `Reflect` writes the record before the spawn and finds a live agent again with `Attach` (reflect.go:99-117, 165-177), which D4 drops.

F3 — MEDIUM, design, decision-record.md D4 Bound
- **Claim broken:** a timed-out agent refiling issues is no worse than today.
- **Counterexample:** a persistent `lym selfreport create` failure, such as GitHub down or bad auth, after the agent filed k issues.
  - The agent ends its turn with no report (stencil Step 4), the deadline passes, and the record clears.
  - The next tick finds the count still at or above `reflect_every` and starts again at once.
  - This repeats every `timeout_min`, refiling the k issues each cycle with no backoff or cap.
- **Today's code:** a reflection retries only when the run itself resumes (reflect.go:182-186).

F4 — MEDIUM, design, decision-record.md D2 ("The copy holds the hub friction directory's lock, waiting for it")
- **Claim broken:** the dobby holds the lock only briefly.
- **What the dobby's step does under the lock:**
  - `StopStrand`, which calls reed and tmux.
  - It deletes notes and copies every note into the attempt directory.
  - `Start` blocks until the agent is past startup (run.go:575-587, dobbyagents.go:72), with no stated bound.
- **Land's side:** Land's wait has no bound and no pause check, unlike `acquireLandLock` (land.go:442-475).
- **Unspecified placement:** D2 does not say whether the copy runs inside the land lock. If it does, a stalled agent start holds up every landing in the hub.

F5 — LOW, design, decision-record.md D2 (temp name, suffix and mark)
- **Counterexample:** a crash after some files were renamed into place but before the mark was written.
  - The resume copies again, and each taken name gets a non-clobbering suffix, so duplicate notes appear.
  - A file left under its temp name is ignored by the scan and never deleted. Because it remains, its run subdirectory is never "left with no entry", so the subdirectory stays forever.

F6 — MEDIUM, design, decision-record.md D6 Bound and `lym reed detach`
- **Why:** the reed server is hub-wide, with one session per worktree (server.go:33-47), and reed binds `switch-client` (bindings.go:127).
- **Counterexample:** an operator's own terminal attached to the orch session switches to the task session to watch it. `Close-Window` detaches that client, which ends the operator's attach and closes their orch window too.
- **Missing:** the Bound does not say that "every client" includes operator terminals or clients that switched in.

F7 — MEDIUM, design, decision-record.md D6 ("which the tmux-tier test pins", Windows)
- **Tmux pin:** the pin is an acceptance criterion, not an existing test. No test in the repository runs `detach-client` against `lym reed attach`; the only use is `areacli/area_test.go:459`. termwindow.go:163 claims it in prose only.
- **Windows:** native Windows runs psmux. `detach-client` is in neither the required nor the optional subcommand list (probe.go:20-55). psmux's detach exit code and Windows Terminal's `closeOnExit` result are not recorded or pinned.
- **Effect:** the rubric's unpinned-tool-fact rule applies.

F8 — MEDIUM, design, decision-record.md D6 predicate
- **Clause at fault:** "or `Close-Window` is in its history".
- **Counterexample:** a goto back to `Run-Shed` or earlier after `Close-Window` has run.
  - `shedengine.Goto` only appends to history (goto.go:168, 305), so `Close-Window` stays there.
  - The predicate then reads the window as closed, and `reopenWindow` opens none while agents run again.

F9 — LOW, consistency, decision-record.md D6 ("`lym machine start`'s window opening read it")
- **Why the premise fails:** `openWindows` opens one window per started prime or beam worktree that `lym beam start` brought up, never a task pair's window (machinecli/start.go:368-410, doc.go:38).
- **Effect:** the predicate has nothing to gate there, so the clause asks for dead wiring.

F10 — LOW, consistency, decision-record.md D1 Rationale and Goal
- **Claim broken:** a deploy makes in-flight runs resume under the new code. A live process keeps its old code.
- **Old loom Go driver:** a driver mid-run when the deploy lands still runs the old reflection. That case is harmless.
- **Old batten pass:** an old batten pass in flight at `Run-Shed` can see a child that stepped the new stub, then walk `Land` with old code and no hand-off.
  - That run's notes are then never reflected.
  - The run still ends, but the record does not list this case, which the focus asks about.

Throwaway repositories created: none.

Tool calls:
1. Read `internal/reedengine/server.go` and `bindings.go` to learn the reed server's scope and whether reed binds `switch-client`. My context lacked both, and F6 depends on them.
2. Read `internal/shuttleengine/run.go` (`StartGated`) to see how long `Start` blocks. My context lacked it, and F4 depends on it.
