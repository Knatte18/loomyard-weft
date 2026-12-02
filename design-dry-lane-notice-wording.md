# The dry fast-lane notice names the run going and what waits

`dry-lane-notice-wording` · Task · enhancement, dobby · running · Code-Burler-Review

## Seen (2026-12-02)

The dobby posts `<project>: the fast-lane project has no released task that can start before another entry is done`
the moment a lane's last startable task starts (`noticeDryLanes` in `internal/dobbyengine/starts.go`).
That is by design, so the next task is proposed while the current one runs, but it reads as a lane with nothing going:
it came for `fabric-core` while `fabric-reader-first` started, and for `gate-farm` while `farm-run-shell-locale` started.

## Idea

The notice names the member run going and the released tasks that wait on it, such as
`gate-farm: farm-run-shell-locale runs; farm-tmux-rest-diagnose waits on it; no other released task can start; way forward: propose the next task to the operator`.
