```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision end to end on one concrete case.

**Findings**

1. **MEDIUM — D4/D3: under tenting, the reflection agent cannot reach the hub friction directory.**
   - Case: the prime's dobby reaches the threshold and starts the agent through its agent shuttle. The agent must read notes under `<hub .lym>/friction/<slug>/` and write its report there.
   - The agents the dobby starts today, such as the board tidy, write only under their own worktree's `.lym/beam/…`.
   - `shuttleengine/tenter.go` builds a confinement from grants, and a confined session is granted its worktree (`PATTERN-lym-files`). The hub's board-level `.lym` sits outside the dobby worktree, so a tented reflection agent may be denied the read, the report write, or both.
   - The record is silent on this. Under `shuttle.tenting` the step would then time out on every batch and never delete anything, so the directory grows without bound.
   - Fix: either the dobby hands the agent a copy of the covered notes and a report path inside its own worktree's `.lym`, or the record states the grant the agent needs and who adds it.

2. **MEDIUM — D6: an unpinned tool fact.** The record says the window closes once its attach ends.
   - `internal/termwindow/termwindow.go` lines 8–12 say the Linux window closes only on a **0** attach exit. On any other exit it keeps an interactive shell until the worktree is removed. On native Windows, the profile's `closeOnExit` decides.
   - The record neither states that `lym reed attach` exits 0 when another client runs `detach-client`, nor pins it.
   - Unpinned, the purpose (the window closes before `Land`) is met only if that exit code is 0.
   - Fix: state the observed exit code and pin it in the tmux-tier `reedengine` acceptance test, by asserting the attach process exits 0. Also name the Windows Terminal profile case as a bound.

3. **LOW — D4: the settle path does not stop the agent.** When the report exists, the settle step deletes the covered notes and clears the record, but never stops the agent's strand.
   - `settleTidy`, which D4 cites as its model, calls `stopTidyStrand` on report.
   - A live agent that has already written its report would keep its window, and its slot in the account's usage, until its own timeout.
   - Fix: say the settle stops the strand on report too.

4. **LOW — D6: a skipped row may stop the reopen.** With `batten.close_window` off, the row is skipped by its entry gate.
   - If a skipped row is entered in the status history, the new "`Close-Window` in history" test stops the reopen-on-resume for a window that was never closed.
   - Fix: key the test on a row that ran, not one that was skipped, or state that skipped rows leave no history entry.

**Cases walked**

- D1: a run at `Finalize` Done whose next row is `Friction-Reflect`, resumed under the new binary. The stub returns Done and the run ends. Purpose met.
- D2: `Land` over a task worktree holding `loom-halt-1.md`, an agent note, `friction-20261201-…/` and `reflection-report.md`. It copies the two `.md` notes, sets the mark, and a resume copies nothing. The records stay whole for `readHaltNotes`. Purpose met.
- D3: a run landed on its owner machine has its notes in that machine's directory. Purpose met, apart from finding 1.
- D4: six runs' notes, two dobbies. One takes the lock, writes the record, starts the agent, then settles on the report and deletes the covered notes; a seventh run's notes stay. Purpose met, apart from findings 1 and 3.
- D5: notes from three slugs, each issue's provenance naming every slug it came from. Purpose met.
- D6: `Run-Shed` Done → `Close-Window` → `lym reed detach` → the attach ends → the window closes (if the exit is 0) → `Land` → a resume at `Land` sees `Close-Window` in its history and opens no window. Purpose met only conditionally (finding 2); finding 4 covers the row-off case.
- D7: no change to any mechanism. Purpose met.

**Tool calls**
- grep in `reedcli/window.go`, `termwindow` and the `shuttleengine` tent files: whether the window loops on attach and which grants a tented agent gets; my context held neither.
- `sed` of `reedcli/window.go` and grep of `tenter.go`: how the window launches and which grants exist; context lacked them.
- grep in `termwindow.go` and `reedengine/attach.go`: what the window runs and whether attach loops; context lacked it.
- Read of `termwindow.go` lines 1–12: the close-on-exit rule; context lacked it.
