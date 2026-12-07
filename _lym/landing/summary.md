# Push reed's status bar fields from the watchdog, not per-redraw jobs

reed's three-line status bar ran three `#()` jobs: `slack bar` for the Slack and away toggles, `beam autonomy-bar` for the autonomy toggle and `fabric sync-status` for the sync field.
tmux runs a status job for each attached client at every redraw (`status-interval` 5), so a hub with many sessions and clients started a steady stream of short-lived processes.
Each one is a whole process start for one line of output, and those for the sync field or an orch's toggles also read config and hub state.

Measured on the old binary, 20 calls each, wall time and CPU time (user + sys) per call:

| command | wall | CPU |
|---|---|---|
| `fabric sync-status --hub <hub>` | 27 ms | 36 ms |
| `slack bar --dir <prime>` | 47 ms | 46 ms |
| `slack bar --dir ''` (a task's session) | 21 ms | 26 ms |
| `beam autonomy-bar --dir <prime>` | 47 ms | 60 ms |
| `beam autonomy-bar --dir ''` | 40 ms | 49 ms |

Only wall and CPU totals per call were taken.
The empty-directory calls read no hub state for the toggle's orch and still cost a large share of the full call,
from which it is inferred, not measured, that process start and wiring weigh heavily.

## What changes

- **The bar draws options, never jobs.**
  The sync field reads the server-global option `@lym_sync_status`.
  The toggles read the session options `@lym_slack_state` and `@lym_autonomy_state`, matched against the same state words as before.
  `TestStatusFormats_RunNoJob` pins that no status-format line holds a `#()` job.
- **The hub's watchdog computes and pushes them** (`internal/reedcli/barpush.go`).
  A bar push goroutine runs beside the discovery loop for as long as the daemon lives.
  It computes the sync field once per wake and each entered session's Slack and autonomy lines in-process.
  It sets in tmux the fields that changed or that a fresh session may lack (`reedengine.PushBarState`),
  one tmux call per such session, so a session that ended meanwhile fails no other.
  A redraw therefore starts no process; tmux is spawned only to set such a field.
- **Cadence.** The push runs at once, then every 5 s after a run that changed a field, doubling to 30 s while nothing changes.
  A click on the Slack, away or autonomy toggle writes a bar refresh signal (`reedengine.RequestBarRefresh`, file `reed-bar.signal` in the hub scratch directory).
  The push watches it and runs again at once, no sooner than one second after its previous run.
  A session the watchdog enters, and a cold boot's discover signal, wake it the same way.
  After a discover signal it sets every field again, and after a session left and entered again it sets that session's fields,
  since a session booted afresh under an old name holds none of them.
- **Which sessions get orch toggles.** The watchdog reads each session's button place when it enters the session,
  and again at later discovery cycles while the read fails.
  The prime's and a beam's session get their anchor as the orch directory; a task's session gets none and draws the away toggle alone, as before.
- **The three hidden verbs are removed.**
  Their logic stays with its owners: `slackcli.BarLine` computes the Slack state line and `fabriccli.SyncStatusLine` the sync field.
  The autonomy word mapping moves into the reed CLI next to the push.
  The pins of the three job lines and their compose functions in `panebin.go` are gone.
- **Docs and guards.** The reed engine and reed CLI package docs, `docs/overview.md`, and `PATTERN-daemon-wakeups` with its scan list name the new loop.
  `internal/reedcli/barpush_test.go` joins the allowed long sleepers of the tier purity test: its sleeps run on a `testing/synctest` fake clock.

## Design decisions

- **Behaviour that differs from the jobs.**
  A change made by hand rather than by a click, such as a config edit of `beam.autonomy` or a presence change through Slack, reaches the bar within the push's cadence, at most 30 s, where the jobs showed it within 5 s.
  The sync field, which counts minutes, can lag by the same bound.
  A prime or beam session now shows its orch toggles even when it renders no action-row button.
  Before, the orch directory was set only together with a non-empty button row.
  So that those toggles' clicks run in the worktree, such a session now holds its anchor in both `@lym_orch_dir`
  and `@lym_button_dir`, which also draws the RC button in its agent panes.
- **Relation to the typing-lag study** (`docs/research/reed/typing-lag/report.md`): the study found the jobs add no measurable delay to a key's echo, and recommends giving the tmux server CPU ahead of the hub's work.
  This change does not act on that recommendation; it removes the per-redraw process churn the jobs cost the machine.

## To check by hand

- **Claude Code's own status line still starts a process per refresh.**
  The `claude statusline` command set as each launched session's status line was measured at 44 ms wall and 58 ms CPU per call.
  Claude Code runs it, not tmux, so a pushed tmux option cannot replace it; it is left for a separate change.
  Short-lived `gate status` processes seen alongside the bar jobs are not started by reed and are unchanged too.
- **The hub's load after the change is not measured.**
  Before the change, with about eight runs in flight, `ps` showed 118 processes of this binary at once, each taking 50 to 130 % of a core for its short life.
  That count covers all of them, not the bar jobs alone.
  Take the same figures with the same number of runs once this binary is installed.

## Merge danger

**Door:** two-way
**Blast radius:** reed

A running tmux server keeps the status formats an older build pinned until the first reed operation of this build re-pins them, for example an attach.
Until then its `#()` jobs call the removed verbs: the slack and autonomy toggles are not drawn, the away toggle draws unlit and the sync field may show the command's error text.
A revert restores the jobs and the verbs; the pushed options left on a server are then unread.
