# Decision record — Reflect friction at hub level, after the run lands

## Goal

Take the friction reflection out of the run, so a run's agent work ends at `Finalize` and its window can close before batten's `Land` and `Worktree-Teardown`.
Batten's `Land` hands the run's friction notes to the hub's friction directory on its machine.
The dobby reflects over the notes of several runs at once with one agent, which files each distinct lym problem once, and then deletes the notes it covered.
A new batten `Close-Window` row closes the task's window right after `Run-Shed`.
Runs in flight in any hub when the new binary is deployed still resume and end.

## Scope

In:

- The loom recipes that carry `Friction-Reflect` (arras, and through it tapestry, darn, hardener, sampler) keep the row as a stub that reflects nothing.
- `Land` copies the run's friction notes into the hub friction directory.
- A dobby step that starts, settles and times out the reflection agent, with its own covered-notes record and retry state.
- The reflection stencil reworded for notes from several runs.
- A batten `Close-Window` Command row after `Run-Shed`, a reed verb that detaches the clients of a task worktree's session, and no window reopen while the run stands at that row or a later one.
- The PATTERN background wording the design changes, and a board note to drop the stub row later.

Out:

- Reflection of a cancelled run's notes: a cancelled run never reaches `Land` and its notes stay in its records archive, as today.
- A run outside a hub (standalone `lym loom run`): no batten `Land` runs, so its notes stay in the worktree unreflected.

## Decisions

### D1 — Friction-Reflect stays as a stub row

The `Friction-Reflect` row stays in every loom recipe that has it, still the sole terminal after `Finalize`, with the same name and engine name `FrictionReflect`.
Its producer reflects nothing: it returns Done at once and spawns no agent.
`loomcli`'s reflection closure, its call of `frictionengine.Reflect`, the `loomengine.LoomFrictionLock` lock and the timestamped archive of covered notes go away.
The step envelope's `friction` key reports `skipped` for every run.
The run files a board note asking to drop the stub row once no run whose status names `Friction-Reflect` can remain in any hub.

Rationale: row names are durable on-disk identities and shed has no row rename or alias mechanism: a status naming a removed row has nothing to resume on (`internal/shedengine/status.go` tolerates missing fields but maps no row names).
A deploy gives every hub on the machine the new binary at once, so every later batten pass and loom driver runs the new code, and a run standing at `Friction-Reflect`, or at `Finalize` with it next, ends through the stub once its driver runs the new code.
A live loom Go driver and a batten pass in flight keep the old code until they exit;
an old loom driver runs the old reflection, whose clean report archives its notes, so `Land` hands none of them on;
one that fails or is killed after filing leaves its notes live, the first Open risk.
The stub costs no time, so the run's agent work still ends at `Finalize`.

### D2 — Land copies the run's notes to the hub friction directory

`Land` gains a hand-off that runs first in `Call`, before the land lock and the landing check, so it runs for every run that reaches `Land`, whether or not it landed code.
It copies the run's notes into the hub friction directory's run subdirectory for the slug (D3):
every `*.md` file of the task worktree's live friction directory (`loomengine.LoomFrictionDir`) except the reflection report name.
The timestamped archive siblings an older reflection left are already reflected and are not copied.
It copies only when the pair's `loom.friction.model` is set, so a run with the reflection off hands nothing on, as today it reflects nothing.
The copy is a function of `internal/friction`, so friction notes keep their one writer;
`battencli` wires it into `Land` as a seam on `LandDeps`, handing it the friction and hub directory paths.
The function copies from a source directory into a destination run subdirectory that its caller names;
`Land` names the live friction directory and the slug's run subdirectory in the hub directory.
The function does file work alone and stays inside `internal/friction`'s closed import set, so the hub friction lock stays in its callers, and `Land`'s polling wait with it.
It takes the note names to skip and reports each note it renames into place to a callback, through which `Land` adds that name to the mark below.
The hand-off holds the hub friction directory's lock, which the dobby holds only for file work and stopping a settled strand (D4).
It waits for the lock outside the land lock, polling with the doubling interval and pause check `acquireLandLock` (`internal/battenshed/land.go`) uses;
a pause request pauses the row as that wait does, and the resume runs the hand-off again.
It gives up after 10 minutes, with a warning that the notes were not handed on.
Under the lock it first removes leftover temp-named files in the slug's run subdirectory, then writes each note under a temp name the scan ignores and renames it into place.
The step copies and never moves: the notes stay in the task worktree's tracked records, so the run's records archive keeps them and `reportengine`'s halt-note read of that archive is unchanged.
A batten per-row mark, named in `runMarkerSuffixes`, lists the note file names already handed on, each name added right after its rename.
The hand-off copies only live notes the list lacks, so a crash resume repeats no copy, and after a `lym batten goto` back to `Run-Shed` the re-run child's new notes are handed on.
A failed copy or a wait given up warns and never stands the row Stuck, since the reflection never changes a run's outcome: that run's notes are then not reflected and stay only in its records archive.

Bound: the step writes only under the slug's run subdirectory and reads only the run's own live friction directory.
The mark bounds it to one hand-off per note, and a goto skips none;
a mark lost or cleared, a `.lym` cache, can still hand the same notes on twice, which can file one issue twice.
Its wait for the friction lock lasts at most 10 minutes and holds no other landing of the hub, since it runs before the land lock.

Rationale: `Land` is the last row that sees the task worktree before `Worktree-Teardown` deletes it, and it runs for every run whose `Run-Shed` returned Done.
Copying keeps the run's records whole, since the stop report reads halt notes from the archive.

### D3 — The hub friction directory

The hub friction directory sits under the hub's board-level `.lym`, named by one `lymdirs` constant.
It holds a `runs` subdirectory with one subdirectory per run slug, kept apart from the reflection's covered-notes record, retry state and lock beside it.
It is machine-local: each machine reflects the runs that landed on it, so one friction seen on two machines of a hub is filed once per machine.
It is a cache in `PATTERN-lym-files`' sense: every note in it is also in its run's tracked records archive, and an absent directory reads as empty.

Rationale: `Land` runs on the run's owner machine (`PATTERN-owner-machine`), so a machine-local directory needs no cross-machine claim of who reflects which notes; a tracked directory under Bolt would sync to every machine and let two machines file the same notes.

### D4 — The dobby's reflection step

Every dobby on the machine runs a reflection step on each tick, beside the board-tidy step.
The step takes the hub friction directory's lock without waiting; a dobby that does not get it skips the step for that tick.
The lock covers reading and writing the record and the retry state, copying and deleting notes, and stopping a settled strand;
the step releases it before it starts an agent, and the record alone keeps a hub to at most one reflection in flight per machine.

The record names the worktree of the dobby that started the reflection, the starter, whose shuttle runner alone finds the agent's run and whose `.lym` holds the attempt directory and report.
A dobby whose worktree is not the one the record names never stops, extends or clears that reflection while that worktree exists: it skips the step for the tick and releases the lock.
When the named worktree is gone, or the record's deadline passed more than 24 hours ago, any dobby clears the record and keeps every note;
the second case frees the machine's reflection when the starter's dobby stays down while its worktree stands.
A beam dobby that exits because its worktree is gone also stops the reflection agent it started, through `exitWorktreeGone` (`internal/dobbyengine/loop.go`), as it does the tidy and describer agents.
That stop goes through the prime's shuttle runner, and whether it reaches a beam's strand is unverified: the tidy and describer agents share that limit.

Under the lock:

- With a reflection in flight in the covered-notes record, the starter's own dobby settles it, whatever the model setting reads.
  When the report file exists, it stops the agent's strand and deletes every covered note in the hub directory.
  It also deletes each run subdirectory left with no entry or holding only temp-named files, and every older attempt directory.
  It then clears the record, resets the retry state and logs a dobby line naming the report.
  When the record's deadline, moved later by the agent's usage-limit waits as the board tidy's is, has passed, it stops the strand and clears the record, leaving every note for the next reflection.
  It then counts a failed attempt in the retry state.
  A record that names no strand, left by a crash between the start and the strand's write, settles the same way:
  its report settles it, its passed deadline clears it, and otherwise it waits.
- With none in flight, the dobby worktree's `loom.friction.model` set and the retry state's next start passed, it counts the run subdirectories holding notes.
  At `loom.friction.reflect_every` or more it copies the notes present into a fresh attempt directory under the dobby worktree's own `.lym`, beside the board tidy's.
  The copy is made by D2's `internal/friction` copy function, which the dobby step calls once per slug the scan found.
  Each call copies from the slug's run subdirectory in the hub directory into the attempt directory's run subdirectory for that slug.
  It passes no names to skip and no rename callback, and each note goes under a temp name and is renamed into place.
  The attempt directory keeps the `runs/<slug>/` layout, so the agent learns each note's slug from its path.
  It writes the record naming its own worktree, each covered note by its path in the hub directory, the attempt directory, the report path in the attempt directory and the deadline, then releases the lock.
  It then starts one agent over the attempt directory's copies and adds the strand's GUID to the record;
  if that update fails, it stops the strand, as `spawnTidy` does when its record write fails.
  A record that cannot be written starts no agent.
- A note that reached the hub directory after the record was written is not in it, and stays for the next reflection.

The retry state holds a failed-attempt count and a next-start time, beside the record, read and rewritten through `internal/state`.
After a failed attempt the next reflection waits `loom.friction.timeout_min`, doubled on each further failed attempt up to 24 hours, and a report resets both.
The dobby line of a failed attempt names it and the next start.

The agent reads and writes only inside the dobby's own worktree, as the board tidy does, so a tented agent's worktree grant covers it.
The model is the dobby worktree's `loom.friction.model`, the timeout its `loom.friction.timeout_min`; the dobby that takes the lock decides the reflection by its own settings.
`loom.friction.reflect_every` is a new key in loom's template, a positive integer, 5 by default.
The agent starts through the dobby's agent shuttle with `agentconfig.RoleFriction`, in a window of its own that lasts at most `loom.friction.timeout_min` plus usage-limit waits; its parent directive names the nearest live orch, as the board tidy's does, and the step posts nothing to the orch.
The single-run spec fields, the row name and the task slug, go.
The record is Go-written JSON read and rewritten through `internal/state`.
`frictionengine` keeps the prompt and the spec, and gains a scan of the `runs/<slug>/` layout that returns each note with its slug;
the step's count of run subdirectories holding notes, the covered-notes list and the prompt's grouped note list all read that scan.
The dobby drives the start and settle.

Bound: the step deletes only files the record names in the hub directory, run subdirectories left empty or holding only temp-named files, and its own attempt directories.
A dobby re-exec or crash mid-reflection leaves the record, and the starter's own dobby settles it on a later tick;
once the starter's worktree is gone, or its deadline passed more than 24 hours ago, any dobby on the machine clears it and keeps every note.
A record cleared that way, or one that names no strand, stops no agent, so an agent still in a usage-limit wait runs until its shuttle timeout and may overlap the next reflection once.
Each failed attempt, one that timed out or whose filing failed and left no report, may file again what it filed before it failed, as a timed-out reflection can today;
the retry backoff bounds how often.

Rationale: one agent over several runs' notes files a friction seen in several runs once; a count trigger batches the way the board tidy does, and the covered-notes record keeps today's crash-safe settle.
One reflection window per hub and machine replaces one reflection per run inside the run's own window, which held the run's window open.

### D5 — The reflection prompt covers several runs

The reflection stencil reads notes grouped by run slug, its note list being D4's scan with one heading per slug, and gives each issue a provenance line naming every slug and note file it came from, in place of the single task slug.
Its instruction to attach evidence from a run directory goes, since the run directories are deleted before the reflection runs; it quotes from the notes instead.
The rewording builds on the stencil as `tent-github-writes` lands it: a tented agent files through a board note when `lym selfreport create` refuses, and its report counts as a clean report.

Rationale: the run directories a note names are gone with the task worktree.

### D6 — The Close-Window row

Batten gains a `Close-Window` Command row between `Run-Shed` and `Land`, gated by `batten.close_window` (true by default) and running `batten.close_window_command`.
That key is read from the template and the board default layer only, as the open command is, with the same placeholders; its default is `{lym} reed detach {task_dir}`.
`lym reed detach` (new) detaches every client attached to the task worktree's reed session and leaves the session and its strands standing; with no client attached it does nothing.
It ends no session or server, so it takes no reed server lock.
On Linux the window `lym reed window` opened closes when its `lym reed attach` exits 0 (`internal/termwindow/termwindow.go`).
That a detached attach exits 0 is unverified: tmux(1) does not state the attach's exit status after `detach-client`, no existing test runs it, and `termwindow` claims it in prose only;
the tmux-tier criterion's test records it.
On native Windows the multiplexer is psmux, whose `detach-client` and its exit status are unverified, so the window may stay open until teardown, as today.
`detach-client` joins reed's optional subcommands (`internal/reedengine/probe.go`), so a multiplexer lacking it logs a warning and `lym reed detach` does nothing there.
Like the other Command rows, the row is Done whether its command succeeds or not, and a failure only warns; a window that stays open closes at teardown, as today.
One batten predicate says a run's window is closed: `batten.close_window` is on and the run's current row is `Close-Window` or a later row (`Land`, `Worktree-Teardown`).
It reads no history, since `lym batten goto` back to `Run-Shed` or earlier only appends to it and the window must open again.
`reopenWindow` reads it and opens no window for such a run.

Bound: the verb only detaches clients of one worktree's session; it ends no process and types nothing into a pane.
Every client viewing the task session is detached, an operator's own terminal and a client switched in from another session through reed's `switch-client` binding included;
a switched-in client loses its whole attach, which closes its window.
The row's place bounds this: the verb runs only from `Close-Window`, after `Run-Shed` is Done, when no agent of the run is working.

Rationale: with the reflection gone, the window stands only through `Land`, which can still take minutes: it waits up to 10 minutes for origin to hold the landed tip and runs a deploy bounded at 30 minutes.
The run's place frees when its board entry ends at the landing's status write (`dobbyengine`'s run place count skips an ended entry), so the next run's window opens while this one stands through `Land`; closing the window after `Run-Shed` cuts that overlap to the time between the entry ending and batten's pass that sees the child done.

### D7 — No Close-IDE row and no run place change

No `Close-IDE` row is added, and the dobby's run place count is unchanged.

Rationale: nothing in lym closes an IDE window, and VS Code's command line offers no way to close one (`code --help`, VS Code 1.149.0, lists `--new-window`, `--reuse-window` and `--wait` and no close option); `batten.open_ide` is off by default.
D6 bounds the window overlap, so holding a run's place until its window closes would delay every next start for little.

## Constraints

- `Friction-Reflect`'s name and engine name stay, per D1; tests and the timing-span map that name it keep it.
- `PATTERN-run-records`' friction capture rule says no note is archived before a reflection covers it.
  The design archives nothing and deletes a note only after a reflection covered it, so the rule's background is reworded to say no note is deleted before a reflection covers it.
  The background also names the `internal/friction` function of D2 as the writer of the hub directory's copies and of the dobby's attempt-directory copies,
  so the overview line's one writer, `internal/friction`, is unchanged.
- `PATTERN-leaf-packages`: `internal/friction` imports only the standard library, `internal/logger`, `internal/stencil` and `internal/stencilstore`, which `internal/friction/leaf_enforcement_test.go` enforces.
  D2's copy function stays inside that set, so the hub friction lock stays in its callers, `battenshed`'s `Land` and the dobby step, never in `internal/friction`;
  `Land` alone polls for it, and the dobby step takes it without waiting.
- `PATTERN-lym-files` lists every run-related cache under `.lym` in its background; the hub friction directory, its record and the dobby's attempt directories join that list, per D3 and D4.
- `PATTERN-cwd-resolution`: `battenshed` stays told-geometry; the caller hands `Land` the friction and hub directory paths.

## Auto-mode assumptions

- The batch size default of 5 matches `beam.board_tidy_every`; no figure from the operator.
- `Close-Window` is on by default, because the window's overlap is the entry's seen fault.

## Open risks

- A run whose old-binary reflection was live or killed after filing when the new binary landed can have the same notes copied by its `Land` and filed twice, once.
- A dobby whose `loom.friction.model` is empty while a pair's is set leaves that pair's handed-on notes in the directory until the model is set.
- A machine whose dobbies are all down keeps its notes until one comes up.
- An old-binary batten pass that walks into `Land` after its child ran the stub hands no notes on; they stay only in the run's records archive.
- A beam whose worktree is removed may leave its reflection agent running:
  `exitWorktreeGone`'s stop through the prime's runner may not reach it, and whether the beam's teardown ends its reed session is unverified.
  The agent's attempt directory goes with the worktree, so it writes no report, and the record is cleared with every note kept.
- A starter dobby that stays down while its worktree stands holds the machine's reflection until its record's deadline has passed by 24 hours.

## Acceptance criteria

- A tier 0 test drives a loom recipe run from `Finalize` Done through `Friction-Reflect` to its end with no agent spawned, and resumes a status whose current row is `Friction-Reflect` to its end (D1).
- A tier 0 `battenshed` test runs `Land` over a task worktree with notes, an archive sibling and a report file: the notes alone land under the slug's run subdirectory, the task worktree's notes stay, a resume copies only notes the mark lacks, and a failed copy warns and leaves the row Done (D2, D3).
- A tier 0 `dobbyengine` test of the reflection step: below the threshold nothing starts; at it one agent starts over copies in an attempt directory; two dobbies sharing the directory start one; a report stops the strand and deletes only the covered notes, leaving a note that arrived later; a deadline stops the strand, keeps every note and delays the next start; an empty model starts nothing and still settles one in flight; a dobby that is not the starter, with the starter's worktree present, leaves the record alone (D3, D4).
- Review: the reflection stencil groups notes by slug, names every slug in the provenance line, keeps the tent board-note path, and no longer asks for evidence from a run directory (D5).
- A tier 0 `battencli` test of the window-closed predicate: a status past `Close-Window` with `batten.close_window` on gets no reopen, one at `Close-Window` gets none, one between `Open-Window` and `Close-Window` still does, one past it with the key off still does, and one whose history holds `Close-Window` and whose current row is `Run-Shed` after a goto still does (D6).
- A tmux-tier `reedengine` test: detaching a session with an attached client leaves the session and its strands standing, no client attached, and the attach exited 0 (D6).
- Review: `internal/battenshed/doc.go` and `lym batten run`'s help describe `Close-Window`, the hand-off step of `Land` and why no `Close-IDE` row exists; `lym reed detach`'s help states it ends no process and detaches the operator's terminals too (D2, D6, D7).
- Review: `pattern/PATTERN-run-records.md` says no friction note is deleted before a reflection covers it, and `pattern/PATTERN-lym-files.md` lists the hub friction directory and the attempt directories among `.lym` caches (D3, D4).
- Review: a board note asks to drop the stub `Friction-Reflect` row (D1).
