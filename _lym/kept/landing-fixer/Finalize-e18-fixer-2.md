verdict: fixed

## Parent changes

## Fixes

- `67594936f` — fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-closed-area` entry in `PATTERN.md` had a rule text of 417 characters, over the 280 cap; it is reworded to 278 characters and keeps the supervisor boot, the per-hub Landlock connect barrier with `areaengine`'s grants, the task session's narrowing through `lym area session` without the hub's tmux socket, and host exits as supervisor verbs.
- `9a8f9a764` — fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`: `internal/shuttleengine/run.go` had grown to 1983 lines, past its ratchet of 1978, through the area wrapping after the engine's `Prepare`; a new `prepareSessionLaunch` in `areasession.go` joins the two steps for the start, resume and relaunch paths, bringing `run.go` back to 1978 lines with the ratchet unchanged. The area error now carries its caller's prefix, and the open path wraps it with `shuttle: open:`. `lym gate test --tier 2 ./cmd/lym ./internal/shuttleengine` passes, 2142 of 2142.
