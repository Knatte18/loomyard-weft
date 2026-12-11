```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's claims and bounds through the bound-breaker lens.

**Findings**

1. **MEDIUM — D6, closing the window: the record states how the terminal behaves without saying where that is pinned.**
   - The record says a window `lym reed window` opened closes once its attach ends. That is true on Linux only along one path. `termwindow.attachLineWaiting` exits the shell only when `lym reed attach` returns status 0.
   - On any other status, the window prints a message and polls until the worktree is removed. When the poll ends with the directory still there, it execs an interactive shell.
   - Whether D6 closes the window therefore depends on `lym reed attach` exiting 0 when the client is detached.
   - On Windows, the profile's `closeOnExit` decides, per `internal/termwindow/termwindow.go`'s header.
   - Fix: pin it in D6. Either name `lym reed attach`'s exit status on detach as a fact backed by the tmux-tier test, or have the acceptance criterion check that the attach exits 0 on detach. Also state that on Windows the outcome rests on the user's `closeOnExit`.

2. **MEDIUM — D4 and the Goal: a new hub-level window appears, which the record does not mention.**
   - The reflection agent starts "in its own window" through the dobby's agent shuttle, the way the board tidy does.
   - Today the reflection runs inside the task's own run, while that run's window already stands. After the change, every reflection opens an extra window that takes a KWin tile outside the run places under `beam.max_runs`.
   - The entry's seen fault is too many windows, so the record should state this bound: at most one reflection window per hub at a time, and how long it lasts.
   - Alternatively, the record could say why this window is acceptable.

3. **LOW — D4, "only one reflection is ever in flight per machine": broken.**
   - The lock and the directory sit under each hub's board-level `.lym`. Two hubs on one machine each run their own reflection.
   - The bound holds per hub per machine. Reword it.

4. **LOW — D4, "with the model empty the step does nothing": breaks settling.**
   - Case: a reflection is in flight, then `loom.friction.model` is emptied. The step neither settles nor times out. The record stays, the strand runs on until its own shuttle timeout, and the covered notes are never deleted until the model is set again.
   - Settling should still run when the model is empty. Only starting a new reflection should depend on it.

5. **LOW — D6, the reopen check against an off gate.**
   - With `batten.close_window` off, the `entry_gate` skips the row. If a skipped row is still written to the history, "Close-Window in its history" turns off the reopen-on-resume for operators who never had the window closed.
   - Fix: base the check on the row having run its command, or state that the skip writes no history entry.

6. **LOW — D2 and D4: a race on removing an emptied run subdirectory.**
   - The settle removes run subdirectories left empty, without the land lock. A second hand-off of the same slug, possible after a lost mark (D2's own bound), can make the slug directory, then have it removed before it renames its file in. The copy fails.
   - Only the warn-and-retry path covers this, and it retries only if `Land` is re-run.
   - The case is very rare, and the notes are still in the archive. Mention it under D2's bound or make the copy recreate the directory.

**Claims attacked**

| Claim | Result |
|---|---|
| D1: a status at `Friction-Reflect` resumes through the stub | Held |
| D2: copying and never moving keeps the notes in the records archive | Held. `loomcli/commitrecords.go`'s help says the commit stages the friction notes under `_lym/loom/friction/` |
| D2: only `*.md` is copied, excluding the report, so `reflection-covered.json` and the archive siblings are skipped | Held |
| D2: one hand-off per run through the mark | Held as bounded; double filing after a lost mark is stated |
| D2/D4: copy against a concurrent settle | Broken in a rare case (finding 6) |
| D3: machine-local placement and Land on the owner machine | Held |
| D3: the directory is a cache because every note is in the archive | Held (same evidence as D2) |
| D4: one reflection in flight per machine | Broken (finding 3) |
| D4: a late note stays for the next reflection | Held. The record lists exact paths and the copy renames into place |
| D4: a re-exec mid-reflection is settled by the next tick | Held |
| D4: empty model does nothing | Broken for an in-flight reflection (finding 4) |
| D4: the change removes a window | Partly broken (finding 2) |
| D6: detaching closes the window | Unpinned and conditional (finding 1) |
| D6: no reopen once `Close-Window` is in the history | Held for the gate-on case, open for gate off (finding 5) |
| D6 rationale: the slot frees when the board entry ends, before `Land` | Not verified. My grep did not find the done-status write in `landingshed` or `battenshed/land.go`. The record rests on the exploration subagent's report of `EntryEnded` |
| D7: VS Code's command line has no close option | Held. `code --help` for 1.149.0 is in my context |

I ran four reads (three calls on budget; the fourth went over the cap):
- grep of `internal/termwindow` for how the window launches the attach and when it closes; my context lacked how the window's shell exits.
- grep of `landingshed` and `land.go` for the done-status write, and of the dobby packages for agent grants; my context lacked where the entry ends. Both came back empty.
- `attachLineWaiting` and the friction commit staging; my context lacked the exit condition and whether late notes are committed.
- An earlier sweep in the same budget found the friction commit in `loomcli/commitrecords.go`.
