```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced the code paths that already write, reset or read the state each decision changes. Two findings are MEDIUM and four are LOW; one of the MEDIUM findings and two of the LOW ones rest on paths I did not read.

**Findings**

- **MEDIUM, D3/D4: a tented reflection agent may be unable to write its report.**
  - Today the reflection agent writes its report inside its own task worktree, at `_lym/loom/friction/reflection-report.md`, and a confined session is granted its worktree.
  - The board tidy writes into the dobby worktree's own `.lym/beam/tidy/`, which is granted for the same reason.
  - D4 puts the report under the hub's board-level `.lym`. That is the Bolt-side sibling, outside the dobby worktree.
  - If the agent runs tented, its write grant may not cover that path. It would then never write the report, every reflection would hit its deadline, and the notes would never be deleted.
  - The record does not say whether the report path is granted or where it sits. A fix is to put the report and the agent's working files in a path a tented session is granted, or to state the grant.
  - My last tool call, a search for how shuttle composes write grants, found nothing, so this is unconfirmed.

- **MEDIUM, D6: `lym machine start` reopens the window that `Close-Window` closed.**
  - `machinecli/start.go` `openWindows` opens a terminal window, plus the workspace, for every worktree it started (`startStarted`). It does not check batten's row.
  - D6 bounds only `battencli.reopenWindow`, through `pastOpenWindow`. A pair standing at `Land` or `Worktree-Teardown` during a machine start, for example after a reboot or a wake, gets its window back.
  - The record is silent on this path. The fix is either to name it as accepted or to make the batten-history check one rule that both paths read.

- **LOW, D2: `lym batten goto <slug> --to Land` may undo the hand-off mark.**
  - battenshed's doc names this goto as the way back from a paused `Land`.
  - If the goto, or a fresh status seed through `ClearRunMarkers`, clears batten's per-row marks, a re-run of `Land` copies the notes again after a reflection deleted them. D2 already accepts one double filing for a lost mark.
  - The record should say whether a goto keeps the hand-off mark. I did not read the goto's marker handling.

- **LOW, D6: the window may not close on Windows.**
  - `internal/termwindow` says that on Windows the terminal profile's `closeOnExit` decides whether the window closes after the attach exits.
  - D6 says without condition that "A terminal window `lym reed window` opened closes once its attach ends". That holds only where the profile closes on exit.

- **LOW, D3/D4: run subdirectories share one namespace with the directory's own entries.**
  - The slug subdirectories sit beside the covered-notes record, the lock and the reports.
  - A slug equal to the reports directory's name, or to the record's or lock's name, would collide.
  - The record should keep run subdirectories in a namespace of their own, or name the reserved names.

- **LOW, D4: the dobby that wins the lock picks the settings.**
  - Each dobby reads `loom.friction.reflect_every`, `loom.friction.model` and `loom.friction.timeout_min` from its own worktree's config stack.
  - With several dobbies on one machine, whichever takes the lock on a tick chooses the threshold and model.
  - Harmless, but unstated.

**Paths traced**

D1, stub row:
- `loomshed` interrupt policy (Reinvoke): survives.
- `reportengine/timingspans` row-to-phase map: survives.
- The `friction` step-envelope key from `halt.go` (always `skipped` now): survives.
- `driftwiring` friction directory and archive-prefix paths: survive, with no archives any more.
- `sharedbootstrap`'s commit and first-seed clear of the friction directory: survive.
- `halt.go` halt-note writes during the run: survive.

D2, Land copy:
- `reportengine/stops.go` `readHaltNotes`, which reads the records archive: survives, because D2 copies and never moves.
- `Land`'s re-run from the top on resume: survives through the mark.
- Seed-Child's run settings feeding the pair's `loom.friction.model`: survives.
- Worktree-Teardown's deletion after `Land`: survives.
- The goto to `Land`, or `ClearRunMarkers`: unverified (LOW above).

D3/D4, hub directory and dobby step:
- Tented agent write grants: possibly breaks (MEDIUM above).
- Dobby re-exec mid-reflection: survives through the record.
- Usage-limit deadline extension, as the board tidy does it: survives.
- Several dobbies on one machine: survive through the lock (LOW above on settings).
- Hibernate and pause apply to the agent's strand as they do to the tidy's: survive.

D6, `Close-Window`:
- `battencli/arm.go` `reopenWindow` at line 836: survives with the change.
- `machinecli/start.go` `openWindows`: breaks (MEDIUM above).
- Revive of a halted child's strands: happens only before `Run-Shed` ends, so it survives.
- Teardown's `EndSession` after a detach: survives.
- KWin tile freeing (`kwinplace`): survives.
- Windows `closeOnExit`: conditional (LOW above).

D7: no path affected.

**Tool calls**
1. Searched for the window-opening command key and `termwindow` openers, to find every path that opens a task window; my context had only `reopenWindow`.
2. Searched for `OpenWindow` and `reed window` callers, to find window openers outside batten.
3. Read `machinecli/cli.go` lines 100–150, to see what the machine verb's terminal seam opens.
4. Searched for `openWindows` in machinecli, to confirm which worktrees `lym machine start` opens windows for.
5. Searched for `OutputFiles` grant handling in `shuttleengine`, to check whether a tented agent gets write access to its output path.
6. Searched for write-grant composition in `shuttleengine`, a follow-up to call 5; it found nothing, so the MEDIUM tenting finding stays unconfirmed.
