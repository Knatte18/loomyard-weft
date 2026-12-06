verdict: fixed

## Parent changes

## Fixes

- `67594936f` — fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-closed-area` entry in `PATTERN.md` had a rule text of 417 characters, over the 280 cap; it is reworded to 278 characters and keeps the supervisor boot, the per-hub Landlock connect barrier with `areaengine`'s grants, the task session's narrowing through `lym area session` without the hub's tmux socket, and host exits as supervisor verbs. `lym gate test --tier 2 ./internal/pattern` passes, 70 of 70.
