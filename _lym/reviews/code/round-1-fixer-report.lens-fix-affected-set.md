```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the set-premise findings and confirming the fix covers every member.

**Findings left unchecked:** none. F1–F4 were searched. F6 and F7 were checked from context only.

**Findings**

1. **LOW**: F3's fix in `internal/kwinplace/planner.go` (`start = min(start+1, len(desktops)-1)`) leaves sibling statements of what `next` does unchanged.
   - `internal/beamsetting/beamsetting.go:163` says `next` "places the window from the desktop after its parent orch's window".
   - `internal/desktophook/template.yaml:3` says "next (the desktops after it)".
   - With the parent on the last desktop, the window now starts on the parent's own desktop, can take a free tile there and records it as home.
   - `countsHome` (`planner.go:52`, "a worktree's home lies one step past its parent's desktop") and the matching `Request.homeIsCounted` comment in `flow.go` are stale for that case too. Behaviour there looks unaffected, since it only matters for the stand-in anchor and still lands on the last desktop.

**Sets that are covered**

- **F1:** no other test or doc expects `tiling.min_tile_*` as a live machine key. The `desktophook/config_test.go:47` and `config.go:30` mentions are the intended retired-key ones.
- **F2:** no reference remains to the removed watch symbols, the `watch-window` verb, the `window-watch` role, `WhenPlaced`, `Flow.Seat` or `kwinplace/watch.go` in `internal`, `cmd`, `docs` or `pattern`. The only `watch` hits left in `kwinplace` are `arm.js`'s caption watch and the new "Nothing watches" line in `doc.go`.
- **F4:** no other comment or doc still describes window placement as moving windows into a grid. `desktophook/window.go:2`'s "tiling grid" is about an operator's own script.

**Tool calls**

1. `git grep` for watch symbols: failed on a pathspec error. I needed it because my context held only the pre-fix search.
2. `git grep` for grid and `min_tile` wording across the repo: my context had no repo-wide search for F1 and F4.
3. `git grep` for watch symbols again, corrected: the post-fix state of the whole F2 set was not in context.
4. `git grep` for `next`-mode wording and `watch` in `kwinplace`: the sibling descriptions F3 touches were not in context.
5. `git grep` for `window_placement` and `WindowPlacementNext` descriptions: the beam template and `beamsetting` wording were not in context.

I created no throwaway repositories.
