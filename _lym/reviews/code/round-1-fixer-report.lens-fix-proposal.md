```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F1, F3, F4, F5, F7, F8, and F2 apart from its deviations).

**1. LOW: F3's clamp (`internal/kwinplace/planner.go`, `start = min(start+1, len(desktops)-1)`) leaves wording about `next` stale.**
- **Case:** the parent is on the last desktop, the mode is `next` and that desktop has a free tile. The window now lands on the parent's own desktop and takes it as home.
- **`internal/beamsetting/beamsetting.go:163`:** it still says `WindowPlacementNext places the window from the desktop after its parent orch's window`. No such desktop exists in this case, and the window starts on the parent's.
- **`internal/desktophook/template.yaml:3`:** it still describes `next` as `(the desktops after it)` with no last-desktop exception.
- **`homeIsCounted` (`flow.go:64`) and `countsHome` (`planner.go:52`):** both say the home "lies one step past its parent's desktop". A window clamped this way now takes a home zero steps past its parent. `firstHubHome` still counts it, so a later window with an unknown parent starts there with no step if no earlier desktop holds a counted home. Before the fix this window took no home.
- Only the wording needs changing: the landing behaviour is what the finding asked for. The `Plan` doc and `_lym/landing/summary.md` were updated; these three sites were not.

No findings on F1, F2's carried-out parts, F4, F5, F7 or F8. For F5, writing the name back happens while `Arm` still holds the script lock. If the script has since unloaded itself, the next run's leftover unload sees it as not loaded and passes.

Tool calls (1 of 6):
1. A repo-wide grep for wording about the `next` mode, because my context did not show `beamsetting.go` or the other places that describe it.

No throwaway repositories created.
