# Push reed's status bar fields from the watchdog, not per-redraw jobs

reed's three-line status bar ran three `#()` jobs: `slack bar` for the Slack and away toggles, `beam autonomy-bar` for the autonomy toggle and `fabric sync-status` for the sync field.
tmux runs a status job for each attached client at every redraw (`status-interval` 5), so a hub with many sessions and clients started a steady stream of short-lived processes.
Each one also loads config and hub state before it prints one line.

Measured on the old binary, 20 calls each, wall time and CPU time (user + sys) per call:

| command | wall | CPU |
|---|---|---|
| `fabric sync-status --hub <hub>` | 27 ms | 36 ms |
| `slack bar --dir <prime>` | 47 ms | 46 ms |
| `slack bar --dir ''` (a task's session) | 21 ms | 26 ms |
| `beam autonomy-bar --dir <prime>` | 47 ms | 60 ms |
| `beam autonomy-bar --dir ''` | 40 ms | 49 ms |

The empty-directory calls do no reading at all and still cost about half, so process start and wiring dominate.

## What changes

- **The bar draws options, never jobs.**
  The sync field reads the server-global option `@lym_sync_status`.
  The toggles read the session options `@lym_slack_state` and `@lym_autonomy_state`, matched against the same state words as before.
  `TestStatusFormats_RunNoJob` pins that no status-format line holds a `#()` job.
- **The hub's watchdog computes and pushes them** (`internal/reedcli/barpush.go`).
  A bar push goroutine runs beside the discovery loop for as long as the daemon lives.
  It computes the sync field once per wake and each entered session's Slack and autonomy lines in-process.
  It sets in tmux only the fields that changed (`reedengine.PushBarState`), one tmux call per changed session, so a session that ended meanwhile fails no other.
  A redraw therefore starts no process; tmux is spawned only when a field's text changes.
- **Cadence.** The push runs at once, then every 5 s after a run that changed a field, doubling to 30 s while nothing changes.
  A click on the Slack, away or autonomy toggle writes a bar refresh signal (`reedengine.RequestBarRefresh`, file `reed-bar.signal` in the hub scratch directory).
  The push watches it and runs again at once, no sooner than one second after its previous run, so a click shows without waiting for the cadence.
- **Which sessions get orch toggles.** The watchdog reads each session's button place once when it enters the session.
  The prime's and a beam's session get their anchor as the orch directory; a task's session gets none and draws the away toggle alone, as before.
- **The three hidden verbs are removed.**
  Their logic stays with its owners: `slackcli.BarLine` computes the Slack state line and `fabriccli.SyncStatusLine` the sync field.
  The autonomy word mapping moves into the reed CLI next to the push.
  The `pinBindingsLocked` pins of the three job lines and their compose functions in `panebin.go` are gone.
- **Docs and guards.** The reed engine and reed CLI package docs, `docs/overview.md`, and `PATTERN-daemon-wakeups` with its scan list (`cmd/lym/daemonwakeups_test.go`) name the new loop.

## Design decisions

- **Behaviour that differs from the jobs.**
  A change made by hand rather than by a click, such as a config edit of `beam.autonomy` or a presence change through Slack, reaches the bar within the push's cadence, at most 30 s, where the jobs showed it within 5 s.
  The sync field, which counts minutes, can lag by the same bound.
  A prime or beam session now shows its orch toggles even when it renders no action-row button.
  Before, the orch directory was set only together with a non-empty button row.
- **Claude Code's own status line is out of scope.**
  The `claude statusline` command lym sets as each launched session's status line also starts a process per refresh, measured at 44 ms wall and 58 ms CPU per call.
  Claude Code runs it, not tmux, so a pushed tmux option cannot replace it; it is left for a separate change.
  Short-lived `gate status` processes seen alongside are not started by reed.
- **No after figures yet.**
  The load with the same number of runs in flight can only be measured once this binary is installed; that measurement is left for after the merge.
- **Relation to the typing-lag study** (`docs/research/reed/typing-lag/report.md`): the study found the jobs add no measurable delay to a key's echo, and recommends giving the tmux server CPU ahead of the hub's work.
  This change does not act on that recommendation; it removes the per-redraw process churn the jobs cost the machine.

## Testing

- `internal/reedengine/bar_test.go`: the toggle formats read the pushed options, and no status-format line holds a `#()` job.
- `internal/reedengine/barstate_test.go`: a push sets every field when nothing is known, only the changed fields otherwise, and nothing for a departed session.
- `internal/reedcli/barpush_test.go`: on a fake clock, the push runs at once, backs off while nothing changes, runs at once on a signal and holds a signal within the floor of the previous run.
- The Slack, beam and fabric tests that drove the removed verbs now call `barLine`, `stepAutonomy` and `SyncStatusLine` directly; a toggle click asserts it requests one bar refresh.

## Merge danger

**Door:** two-way
**Blast radius:** reed

A running tmux server keeps the status formats an older build pinned until the first reed operation of this build re-pins them, for example an attach.
Until then its `#()` jobs call the removed verbs: the toggles draw unlit and the sync field may show the command's error text.
A revert restores the jobs and the verbs; the pushed options left on a server are then unread.
