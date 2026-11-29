# lym batten overview uses about 29% of a core while it runs

`overview-pane-cpu` · Task · bug, batten · running · Code-Burler-Review

## Seen (2026-11-29, Neve)

The prime window's `lym batten overview` (pid 3189, up 5 days 19 hours) shows 28.9% CPU in `ps`, an average over its whole life, while eight runs are in flight.
`internal/statuspane/pane.go` polls the frame every 1 to 8 seconds (`initialWait`, `maxWait`).
Each frame in `internal/battencli/overview.go` builds everything again:
every run's shed status, the dobby view, the orch states and the beam parents.
Nothing in the frame source caches work between polls when nothing has changed.

## Idea

Profile one overview process under load, with `pprof` or a CPU profile written on a signal, to find the hot reads.
Then cache each input by the mtime of its file, or watch the files with `internal/fswatch`, so a poll where nothing changed costs almost nothing.
