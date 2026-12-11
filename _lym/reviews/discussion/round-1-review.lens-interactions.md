```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked each pair of decisions that act on the same state against every path, failure and restart, then checked each acceptance criterion and constraint against the decisions it touches.

**Pairs checked:**
- D1 × D2 (an old-binary reflection's archive meets Land's copy of the live directory): held. A reflection killed after filing gets its notes copied and filed twice, and Open risks already lists this.
- D1 × D2 (the `friction` key reads `skipped` while the copy is gated on the pair's `loom.friction.model`): held.
- D2 × D3 (the copy writes into the slug's run subdirectory, a cache with a lock beside it): held.
- D2 × D4 (Land waits for the lock; the dobby holds it non-blocking for a whole step): **broken**, finding 3.
- D2 × D4 (the pair's model setting against the dobby's model setting): held. Open risks lists this.
- D2's mark × D4's deletion (a lost mark copies again after a settle): held. D2's Bound states it.
- D3 × D4 (a shared record in the hub directory, while the strand, run directory and attempt directories sit in the starting dobby's worktree): **broken**, finding 1.
- D4 × D4 (the record written before the start, against "a record that cannot be written stops the strand", against the crash-safe claim): **broken**, finding 4.
- D4 × D5 (a failed `lym selfreport create` leaves no report, and D4 retries): **broken**, finding 2.
- D4 × D5 (the attempt-directory layout against grouping notes by slug): **gap**, finding 5.
- D4 × D5 (the tented board-note path against "the agent writes only inside the dobby worktree"): held. The board write goes through a lym verb, as the board tidy's does.
- D6 × D7 (the overlap bound): held.
- D6's row (Done whatever the command returns) × D6's predicate (history holds `Close-Window`): held. A failed detach leaves the window open and no reopen follows, which does no harm.
- D6 predicate × `batten.close_window` turned off after the row ran: held. The acceptance criterion intends a reopen in that case.
- D6 × D2 and D6 × D4: held, no shared state.
- Constraint run-records (no note deleted before a reflection covers it) × D4's timeout, settle and older-attempt removal: held, since the originals stay in the hub directory.
- Constraint lym-files × D2 and D3 (cache, also in the records archive): held.
- Constraint cwd-resolution × D2's model gate: held, as long as the pair's model setting reaches `Land` through a seam.
- Acceptance criterion 3 × D4's settle by any dobby: **gap**. No case has a dobby other than the starter settle a reflection (part of finding 1).
- Acceptance criteria 1, 2, 4, 5, 6, 8 and 9 × the decisions they cite: held.

**Findings:**

1. MEDIUM · design · decision-record.md D4 (`Bound` sentence "the next tick of any dobby on the machine settles it"; D3 lock and record placement)
   The shared record lets any dobby take the lock and settle a reflection, but the strand, its shuttle run directory and the attempt directories belong to the starting dobby's worktree.
   - Another dobby's `runnerAgentShuttle` is built over its own worktree. `StopStrand` finds no run there (`FindRun` reads the worktree-local root, `internal/shuttleengine/rundir.go:386`). `removeStrandIfPresent` then returns nil for a strand its own reed state does not track (`internal/shuttleengine/stop.go:292-294`). So the "stop" silently does nothing.
   - `UsageLimitWaitWithin` returns an error for the same reason, so the deadline stands without its usage-limit extension (`internal/dobbyengine/tidy.go:54-58`).
   - The settling dobby can only remove attempt directories under its own `.lym`.
   - Result: a non-starter dobby can clear the record on an unextended deadline while the agent still runs. The next tick starts a second agent over the same notes, which breaks the one-in-flight bound and files the same issues twice. If the starter's beam worktree is gone, its attempt directory and report go with it.
   - Acceptance criterion 3 tests no cross-dobby settle.

2. MEDIUM · design · decision-record.md D4 settle and Bound, with D5
   Under D5's stencil, a failed `lym selfreport create` ends the agent without a report (`friction-template-reflection.md`, Step 4: "If a `lym selfreport create` call fails ... end your turn without writing the report").
   - D4 then waits out the deadline, clears the record and keeps every note.
   - The run-subdirectory count is still at or above `reflect_every`, so the next tick starts a fresh agent at once. Every issue filed before the failure is filed again, once per `timeout_min`, for as long as the failure lasts (for example GitHub being down).
   - D4's Bound names only a timed-out agent and compares it to today. Today a retry happens only when a run resumes (`internal/frictionengine/reflect.go:182-186`). Neither D4 nor D5 states a backoff or bound for this retry loop.

3. MEDIUM · design · decision-record.md D2 ("waiting for it; the dobby holds that lock only for one tick's step") against D4's step
   - D4's step runs under that lock: it stops strands, deletes files, copies notes into an attempt directory and calls the shuttle `Start`, which returns only once the agent is running (`internal/dobbyengine/tidy.go:43-44`, 315). D2 names no bound on that.
   - D2 places the copy as `Land`'s first step before the prime pull. `Call` takes the hub land lock before any step (`internal/battenshed/land.go:202-216`). So a landing waiting on the friction lock also holds every other landing of the hub.
   - The wait checks no pause, unlike `acquireLandLock` (`internal/battenshed/land.go:459-468`).

4. MEDIUM · consistency · decision-record.md D4, second bullet and Rationale
   - The bullet writes the record naming the strand, "then starts one agent", and also says "a record that cannot be written stops the strand again, as `spawnTidy` does". The record cannot name the strand before the start, so it must be written after it (`internal/dobbyengine/tidy.go:315-326`).
   - A crash between the start and the record write therefore leaves an agent running with no record. The next tick starts a second agent over the same notes.
   - That contradicts the Rationale's "the covered-notes record keeps today's crash-safe settle". Today's `Reflect` writes the record before it spawns (`internal/frictionengine/reflect.go:165-177`).

5. LOW · consistency · decision-record.md D4 attempt directory, with D5
   D5 has the agent read notes grouped by run slug and name every slug and note file in each provenance line. D4 says only that it "copies the notes present into a fresh attempt directory", without saying the copy keeps the `runs/&lt;slug&gt;/` layout. That layout is the only place the agent can learn the slugs from, since the single task slug field goes.

No tool calls made; every finding rests on context the manifest already held. No throwaway repositories created.
