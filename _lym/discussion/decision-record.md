## Goal

Hand a run's friction notes on at Land, and close the task window after Run-Shed

Takes: D2, D3, D6 and D7 whole. D3: one `internal/lymdirs` constant names the hub friction directory under the hub's board-level `.lym`, with its `runs/<slug>/` subdirectories and the hub friction lock beside them; the covered-notes record and retry state that sit beside them are named by the part that builds the dobby step (dobby-friction-reflection). D2: the copy function in `internal/friction` (inside its closed import set: standard library, `internal/logger`, `internal/stencil`, `internal/stencilstore`) copies every `*.md` note of a source directory but the reflection report name and the names to skip into a destination run subdirectory its caller names; it first removes leftover temp-named files there, writes each note under a temp name the scan ignores, renames it into place and reports each renamed name to an optional callback; it exports the temp-name test so the dobby part's scan can skip temp names. `Land` (internal/battenshed/land.go) runs the hand-off first in `Call`, before `acquireLandLock`, only when the pair's `loom.friction.model` is set; it polls the hub friction lock with `acquireLandLock`'s doubling interval and pause check, gives up after 10 minutes with a warning, and a failed copy only warns. A new per-row mark named in `runMarkerSuffixes` (rownotice.go) lists the names handed on. battencli wires the seam on `LandDeps`, handing it the live friction directory (`loomengine.LoomFrictionDir`) and the hub friction directory path (PATTERN-cwd-resolution). D6: a `Close-Window` Command row between `Run-Shed` and `Land` in contracts/recipes/batten-recipe.yaml and internal/battenrecipe/names.go; keys `batten.close_window` (true) and `batten.close_window_command` (`{lym} reed detach {task_dir}`, template and board default layer only, as `open_window_command`) in internal/battenshed's ConfigSpec and template.yaml; `lym reed detach` in internal/reedcli over a reedengine detach of every client of the worktree's session, ending no session or server and taking no server lock; `detach-client` joins `optionalSubcommands` in internal/reedengine/probe.go; the window-closed predicate beside `pastOpenWindow` in internal/battencli/arm.go, read by `reopenWindow`. D7: no Close-IDE row and no run place change, stated in the docs. internal/termwindow's claim that a detached attach exits 0 is reworded to what the tmux-tier test records.
Delivers: Every run that reaches `Land` copies its live friction notes into the hub friction directory's `runs/<slug>/` once per note; every task window closes after `Run-Shed` and is not reopened at `Close-Window` or a later row; `lym reed detach`; internal/battenshed/doc.go, `lym batten run`'s help and docs/overview.md's batten section describing `Close-Window`, `Land`'s hand-off and why no `Close-IDE` row exists.
Exports: The `internal/friction` copy function and its temp-name test: production callers battencli's `Land` seam in this part, and the dobby reflection step in dobby-friction-reflection. The hub friction directory constant in `internal/lymdirs`: production callers battencli in this part and the dobby geometry in dobby-friction-reflection. The `LandDeps` hand-off seam: production caller battencli in this part. `batten.close_window` and `batten.close_window_command`: read by the `Close-Window` row and the window-closed predicate in this part. `lym reed detach` and the reedengine detach method: production caller the default `batten.close_window_command` in this part.

## Scope

The part changes these packages:

- internal/friction (about 140 changed lines)
- internal/lymdirs (about 5 changed lines)
- internal/battenshed (about 310 changed lines)
- internal/battencli (about 180 changed lines)
- internal/battenrecipe (about 30 changed lines)
- contracts/recipes (about 12 changed lines)
- internal/reedcli (about 110 changed lines)
- internal/reedengine (about 120 changed lines)
- internal/termwindow (about 3 changed lines)
- docs (about 15 changed lines)

## Decisions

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - batten-run-help-omits-no-close-ide-reason (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier 0 `battenshed` test runs `Land` over a task worktree with notes, an archive sibling and a report file: the notes alone land under the slug's run subdirectory, the task worktree's notes stay, a resume copies only notes the mark lacks, and a failed copy warns and leaves the row Done (D2, D3).
- A tier 0 `battencli` test of the window-closed predicate: a status past `Close-Window` with `batten.close_window` on gets no reopen, one at `Close-Window` gets none, one between `Open-Window` and `Close-Window` still does, one past it with the key off still does, and one whose history holds `Close-Window` and whose current row is `Run-Shed` after a goto still does (D6).
- A tmux-tier `reedengine` test: detaching a session with an attached client leaves the session and its strands standing, no client attached, and the attach exited 0 (D6).
- Review: `internal/battenshed/doc.go` and `lym batten run`'s help describe `Close-Window`, the hand-off step of `Land` and why no `Close-IDE` row exists; `lym reed detach`'s help states it ends no process and detaches the operator's terminals too (D2, D6, D7).
