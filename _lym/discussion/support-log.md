# Support log — close-window-after-run-shed

## Interview

Autonomous mode: no operator answered; every pick below is an auto-pick recorded in the question ledger.
The board held no `Decision for close-window-after-run-shed:` note.

### Turn 1 — exploration

Three explore subagents answered how `Friction-Reflect` runs today, batten's rows and where the window closes, and how the dobby batches the board tidy and where hub-level state lives.
Findings that shaped the design:

- `Friction-Reflect` is the sole terminal of arras, darn, hardener and sampler, run by a Go closure that blocks on one reflection agent and archives the notes in the task worktree.
- Shed has no row rename or alias: a status naming a removed row cannot resume.
- `reportengine` reads halt notes from the run's records archive, so `Land` must copy notes and never remove them from the records.
- The window closes only at `Worktree-Teardown`; a batten resume past `Open-Window` reopens it whenever no client is attached.
- The dobby frees a run's place once its board entry ends, before `Land`.
- The board tidy is count-triggered, non-blocking, settled per tick through a state record; it is the model for the reflection step.
- `code --help` (VS Code 1.149.0) offers no option to close a window.

### Turn 2 — design picks

Picks made on the open points of the entry: stub row kept (D1), copy in `Land` (D2), machine-local directory under `.lym` (D3), any dobby under a lock (D4), `Close-Window` added with a new reed detach verb and the reopen stopped past it (D6), no `Close-IDE` and no run place change (D7).

### Turn 3 — lens review

Six lens forks returned reports; each is saved beside this log.

- interactions 1, failed copy never retried: fixed, D2 now states a failed hand-off leaves the run unreflected; criterion reworded.
- interactions 2 and bound-breaker 6, copy races the settle's subdirectory removal: fixed, the copy holds the directory's lock and the settle removes only a subdirectory with no entry.
- interactions 3, an interrupted old reflection can be filed twice: fixed, Open risks widened.
- interactions 4, resume at `Close-Window` reopens: fixed, the predicate covers the current row `Close-Window` or later.
- interactions 5, the spec's run fields and parent directive: fixed, D4 names the nearest live orch and drops the single-run fields.
- board-scope 1, `tent-github-writes` rewrites the same stencil: fixed, D5 builds on its wording and counts a board-note report as clean.
- board-scope 2, reed server lock for detach: fixed, D6 says it takes none since it ends no session or server.
- board-scope 3, machine-local versus hub-level: fixed, D3 names the per-machine bound.
- walkthrough 1 and existing-paths 1, a tented agent cannot reach the hub directory: fixed, D4 copies the covered notes into an attempt directory under the dobby worktree's `.lym`, where the agent reads and reports.
- walkthrough 2, bound-breaker 1 and existing-paths 4, the window closes only on a 0 attach exit, and on Windows by `closeOnExit`: fixed, D6 states both and the tmux-tier criterion pins the 0 exit.
- walkthrough 3, settle on report does not stop the strand: fixed in D4.
- walkthrough 4 and bound-breaker 5, a skipped row stops the reopen: fixed, the predicate requires `batten.close_window` on.
- bound-breaker 2, a new reflection window: fixed, D4 states its bound and why it replaces the per-run one.
- bound-breaker 3, one reflection per machine is per hub per machine: fixed in D4.
- bound-breaker 4, empty model stops settling: fixed, settling runs whatever the model reads.
- bound-breaker, run place freeing not verified by the fork: rejected, the exploration traced `dobbyengine`'s run place count skipping an ended entry.
- existing-paths 2, `lym machine start` reopens the window: fixed, D6's one predicate is read there too.
- existing-paths 3, a goto may clear the mark: fixed, D2's bound covers a mark lost or cleared.
- existing-paths 5, slug names collide with the directory's own files: fixed, run subdirectories sit under `runs`.
- existing-paths 6, the lock winner's settings decide: fixed, stated in D4.
- leanness 1, Notes for the plan writer repeats `relevant.md`: fixed, section cut.
- leanness 2, D6 and D7 repeat the overlap argument: fixed, D7 refers to D6.
- leanness 3, Scope Out repeats D7: fixed, the two bullets cut.
- leanness 4, Constraints restating decisions: fixed, cut bar run-records, lym-files and cwd-resolution.
- leanness 5, Auto-mode bullet restates D4: fixed, cut.
- leanness 6, Goal repeats D1: rejected, it is a goal point of the entry.
- leanness 7, the D7 review bullet checks nothing: fixed, the doc bullet now checks D7's reason is stated.
- leanness 8, "slot" against the glossary's "run place": fixed.
- leanness 9, D1's note wording: fixed.

## Rejected alternatives

- Removing `Friction-Reflect` from the recipes and adding a row alias in shed: new machinery for one row, where the entry's own stub suffices.
- Moving the notes out of the task worktree in `Land`: drops the halt notes the stop report reads from the records archive.
- Handing the notes on in `Worktree-Teardown` so cancelled runs are covered too: the entry puts it in `Land`, teardown's pair composite is shared with bench pairs, and a cancelled run's notes stay in its archive as today.
- The hub friction directory under Bolt: tracked and synced, so two machines could reflect the same notes and every hand-off would add a Bolt commit.
- Only the prime's dobby reflects: a machine without the prime's dobby would never reflect its runs' notes.
- The agent reading the hub directory directly: a tented agent is granted its own worktree, not the hub's board-level `.lym`.
- Moving the friction keys from `loom` to `beam`: a key move table for no behaviour gain.
- Ending the pair's session at `Close-Window`: duplicates teardown's half; detaching clients closes the window and keeps teardown unchanged.
- A `Close-IDE` row: nothing can close a VS Code window from its command line.
- Holding a run's place until `Close-Window`: delays every next start for an overlap one batten pass long.

## Review rounds

### Round 1

Every finding fixed; F9 fixed differently, since tmux(1) states no attach exit status after `detach-client` and no recorded run exists, so D6 names that status unverified and leaves it to the tmux-tier criterion.

- F1: D4's record names the starter's worktree; only the starter settles while it exists, `exitWorktreeGone` stops the agent, and Q4's any-dobby pick now holds for starts only.
- F2: D2's copy is an `internal/friction` function wired as a `LandDeps` seam; the run-records bullet names it.
- F3: `frictionengine` gains a `runs/<slug>/` scan; the attempt directory keeps that layout.
- F4: D4 writes the record before the start and adds the strand after; a record with no strand settles by report or deadline.
- F5: a failed attempt sets a doubling backoff capped at 24 hours.
- F6 and F11: the hand-off runs first in `Call`, before the land lock, with a bounded, pausable wait; D4 releases the lock before the start.
- F7: the mark lists the names handed on; leftover temp files are removed.
- F8 and F12: the window-closed predicate reads the current row only, and `lym machine start` no longer reads it, reversing the Turn 3 lens review's existing-paths 2.
- Self-check: the lock's scope agrees across D2 and D4; D1 names a failed old reflection; any dobby clears a record 24 hours past its deadline; a no-strand record's overlap and the unverified `exitWorktreeGone` stop are stated; Scope names the retry state.
- F10: D6's Bound names that detaching reaches the operator's terminals.
- F13: D1's Rationale names live old processes; Open risks gains the old batten pass case.

### Round 2

- F1: D4's attempt-directory copy goes through D2's `internal/friction` copy function, the run-records bullet names it as that copy's writer too, and a leaf-packages constraint keeps the friction lock and its wait in the callers.
- Self-check: D2 names the copy function's destination as the caller's, D4 names what the dobby passes, and the lock wording says only `Land` polls.

## Question ledger

- Q1 Keep a stub row or alias removed rows? Auto-pick: stub row (D1), as the entry suggests; no alias mechanism exists.
- Q2 Move or copy the notes in `Land`? Auto-pick: copy (D2), since the stop report reads them from the records archive.
- Q3 Where does the hub friction directory live? Auto-pick: hub board-level `.lym`, machine-local (D3).
- Q4 Which dobby reflects? Auto-pick: any dobby on the machine, one at a time under the directory's lock (D4).
- Q5 Batch trigger and its default? Auto-pick: count of runs with notes, `loom.friction.reflect_every`, default 5 (D4).
- Q6 Add `Close-Window`? Auto-pick: yes, on by default, through a new `lym reed detach` (D6).
- Q7 Add `Close-IDE`? Auto-pick: no (D7).
- Q8 Change where the dobby frees a run's place? Auto-pick: no (D7).
- Q9 Report to the orch after a reflection? Auto-pick: no, a dobby log line only, as today's reflection posts nothing (D4).
