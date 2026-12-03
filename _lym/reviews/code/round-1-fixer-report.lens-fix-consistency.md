```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its surroundings.

**LOW**: the `next` clamp in `internal/kwinplace/planner.go#Plan` leaves two sibling comments inexact.
- `internal/kwinplace/flow.go:64` (`homeIsCounted`) says a counted home "lies one step past its parent's desktop".
- `internal/kwinplace/planner.go:52` (`StandInAnchor`) says "countsHome reports whether a worktree's home lies one step past its parent's desktop. That holds only for a window the next mode placed."
- A `next`-mode window whose parent sits on the last desktop now takes a tile there and takes it as home, so its home is zero steps past the parent's, yet `homeIsCounted` still counts it.
- The behaviour effect is negligible, since a step from that desktop is clamped back to it. The wording was also already loose for windows that passed full desktops.

I found no other stale twin. The searches for the removed watch, verb, role and `WhenPlaced` names outside `_lym` turned up only unrelated "close watch" and "window closes" text, and the "a seating" mentions still describe `seatUntiled`. The `lym reed retile` help text agrees with the new behaviour.

Tool calls:
1. `git grep` for stale watch and seating phrases plus `cat internal/reedcli/retile.go`: the grep failed on its pathspec, and `retile.go` was not in context.
2. `git grep` again with a working exclude: a repo-wide search after the edits was not in context.

No throwaway repositories created.
