```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F2–F5 change set.

**MEDIUM: "an unused window scores 1" is still stated without its condition.**
- Changed text:
  - `internal/shuttleengine/claudeengine/doc.go:179`: "taken as at most five hours, so an unused window scores 1".
  - `template.yaml:31` (`window_room` comment): "taken as at most 5h; an unused window, or one the account's plan lacks, scores 1".
  - The bullet at `docs/reference/claude-accounts.md:230-232`: "An unused window scores 1".
- The code does not hold this. `forecast.go:199` sets `window.horizon = min(window.resetsIn, pacing.horizon)`, so a read, unused window with its reset 30 minutes away scores 1h / 0.5h = 2 at the default horizon.
- The siblings the fix wrote or kept say otherwise. The `windowRoomScore` comment and `_lym/landing/summary.md` both condition the score on "whose reset lies past that horizon", and add that a window near its reset scores higher.
- The 5h cap only covers fresh and lacking windows at a horizon over five hours. It does not make F3's premise, that the wording would then hold unconditionally, true for a read window near its reset.
- The three sites need the same "whose reset lies past that horizon" condition. The plan-lacks clause can stay unconditional, since a lacking window always has the full five hours left.

Tool calls:
1. Searched the repo's `.go`, `.md` and `.yaml` files for `window_room`, `pacing.horizon` and the even-reference wording, because my context held only some of the sibling sites.

No throwaway repositories created.
