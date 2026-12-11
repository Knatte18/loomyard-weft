---
round: 2
focus:
  - "`internal/shuttleengine/tenter.go` `guardedPaths` and the `ProgramPaths` it calls: for each path handed to the probe that may not exist, such as `config.worktree` in a linked worktree's git dir, is a tented launch that must commit there accepted or refused correctly, and can the user act on the way forward a refusal names?"
  - "`internal/shuttleengine/tenter.go` `guardedPaths`: which `config.worktree`, `config` and `hooks` paths of the code repository and of the records store (main checkout, Bolt worktree, the task's records worktree) are probed, and does that match what the goal lists?"
  - "`internal/shuttleengine/tentingrestart.go` `TentingChanged`, `tenterAcceptsRestart`, `restartOnTentingChange` and the relaunch path they lead to: is every guarded path, the engine's own included, probed before a running session or the orch watcher is stopped, how does a run record written before the change behave, and do the doc comments and `doc.go` agree with the code?"
  - "`internal/tenting/tenting.go` `probeScript`: does it report every way the session could write a guarded path, including through a dangling symlink and on a user-owned file or directory whose mode the session can change, with and without tenter's namespaces layer, and does it leave content and modes as it found them, also when `checkTimeout` ends it?"
  - "Can a session rename or replace a guarded path or one of its ancestor directories, with and without tenter's namespaces layer, and does the probe detect it where no mount refuses it?"
  - "`docs/research/llm-code-run-unconfined.md`, `docs/research/README.md` and the `internal/shuttleengine` package doc: do they claim only what the probe detects, per session kind (Claude and Codex) and for write grants beneath a guarded directory?"
---

The entries cover the diff `44a3bf285e7de5640384aa98bb4c3f17b83c61cd..HEAD`.
