```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged F1 and F2, both fixed as proposed. I found one LOW issue.

**LOW — `firstHubHome` reads each worktree's mode repeatedly while the placement lock is held.**
- Changed text: `internal/kwinplace/planner.go` `firstHubHome` and `Request.homeIsCounted` in `internal/kwinplace/flow.go`.
- `countsHome(worktree)` is called inside the desktop loop, once per entry for every desktop that comes before the first match.
- In production `ModeOf` is `retileWindowMode`, which calls `windowPlacementMode`. That runs `hubgeom.TaskSettingChain` and `dobbyengine.LookupWindowPlacement` (`internal/reedcli/retile.go:31-39`, `placewindowchild.go:217-228`), and both read config from disk.
- With D desktops and N entries that is up to D×N config reads under the placement lock, where N would do.
- Nothing is wrong in the result. The cost grows with the hub and is paid inside the lock.
- A cheap fix is to test the home and window conditions first and call `countsHome` last, or to memoize it per call. The window and home checks are in-memory, so putting `countsHome` last avoids most of the reads.

**F1, other cases I tried (none is a finding):**
- Mode is read at call time, not at placement time. A window placed under `next` whose task is later switched to `same` stops counting. That is the stricter, safe direction.
- `retileWindowMode` resolves the machine's `inherit` value to a concrete mode through `kwinplace.Mode`, so the `== WindowPlacementNext` comparison sees a real mode.
- A worktree removed from the hub makes `ModeOf` fail, so it is skipped. That matches the review's "an entry whose `ModeOf` fails is skipped".
- The prime's entry is excluded by name. `PrimeWorktree` is set from the `primeName` that `placementRequest` already resolves.
- The new `h.req.ModeOf` override in `TestRecordings_PlaceFillsTheHubsFirstDesktopWithRoom` is correct. The harness default `offFor()` returns `same` for every worktree and would have excluded the recorded homes.

**F2 (`placeLocked` log):**
- The `!*needsAnchor && !req.Prime` guard logs "none, the window starts at its home" only for a homed window, since `needsAnchor` is false for a non-prime window only when it has a home or wants a new home.
- A prime window with no home still logs the current desktop, which is the desktop `Plan` starts from.
- The mode-off early return comes before the log, so no case is mislabelled.

Further tool calls:
1. `grep -n "func retileWindowMode" -A30 internal/reedcli/retile.go` — to see what the production `ModeOf` costs and whether it resolves `inherit`. The context showed only its call site.

No throwaway repository was created.
