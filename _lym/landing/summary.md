# Read window_placement above a task's worktree; log its source

A window opened with `desktop.window_placement: next` stayed on the active desktop.
The prime's `beam.window_placement` was unset, yet the task worktree's own `beam.yaml` held the value the prime had when the worktree forked.
That frozen value decided the mode, so a change made on the prime never reached a running task's windows.
The journal showed queries with no arm script and no move, and nothing in the lym log said which key or place had set the mode.

## What changes

- `beam.window_placement` of a task, note or plain project is now read from the `run_settings` of the task, note or project (set with `lym board upsert`) and the places above it.
  Its worktree's own `beam.yaml` and local file no longer count, as the two account keys already behave.
  Existing worktrees are repaired too, since the frozen value is simply no longer read.
  The change is in `dobbyengine/tasksetting.go` (`readsOwnFiles`), with the doc comments, the `beam.yaml` template comment and
  `pattern/PATTERN-config-layers.md` updated to say so.
- `lym config beam --set window_placement=<value>` at the worktree or local layer of such a worktree is refused,
  since the written value would have no effect.
  The refusal (`configcli.refuseUncountedSet`) names setting `run_settings` with `lym board upsert`, the beam or prime layer above it, and `--unset` for a value the file already holds.
  A set in the prime or a beam, and a set in a worktree that belongs to no hub, pass as before.
- The error for a bad `beam.window_placement` value (`dobbyengine/config.go`) and for a failed read in `reedcli/placewindowchild.go`
  now point at the `run_settings` of the task or its project and the beam or prime file, no longer at a set in the task's own worktree.
- Each placement plan in `kwinplace` is logged with `mode_from`, the key and place that set the mode
  (`beam.window_placement of <place>`, of the prime, or `desktop.window_placement on this machine`).
  A window under mode `off` now logs that too, before its launch and once it shows, so a window left where it opened says why.
  `retileWindowMode` drops the new return value, so its behaviour is unchanged.

A second window of a worktree that already has one open is covered by the same fix: with the right mode read, it plans for the home desktop.

## Design decisions

- The value is read from above the task rather than refreshed in the worktree's file.
  Refreshing would leave every existing worktree stale and need a migration; reading from above matches how the account keys resolve.
- Only `beam.window_placement` gets this treatment.
  The other per-task keys still read the worktree's own files first.

## To check by hand

- The `lym config beam --set window_placement` refusal in `internal/configcli/configcli.go`:
  the set verb in a task worktree could write a value that no longer counts, and the refusal is the fix for it.
  Run the set in a task worktree and in the prime and confirm the first is refused with the way forward and the second is written.
- The original case was not re-run on a live KDE session:
  with `desktop.window_placement: next` and the prime's `beam.window_placement` unset, run `lym reed window <worktree>` from another desktop
  and confirm the window goes to the worktree's home desktop and the log carries `mode_from`.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
