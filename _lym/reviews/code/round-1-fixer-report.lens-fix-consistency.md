```yaml
lens: fix-consistency
outcome: reported
```

Task: check the round-1 change set for agreement with its surroundings (fix-consistency lens).

**Findings:** no findings.

What I checked against the context:
- **F1 and F3 twins:** the F1 wait now matches the one in `overlay_integration_test.go:55-65`. The other `kill-server` sites I grepped are `ownwindow_integration_test.go:247`, `attachgeometry_integration_test.go:260` and `revive_integration_test.go:108`. All three are outside this change set and outside the review's findings. I did not read them, so I can't say whether any lists right after the kill.
- **F2:** the fake-based `TestEnsureShellWindow` row now pins the `-t` target of the episode-option set. The unset path at `windoworder.go:261` still uses the same `exactSessionWindowTarget` form, so both paths agree.
- **F4 and F7:**
  - The restored fake row in `window_test.go` sits beside the existing global-scope row, with a distinct name.
  - The `window_integration_test.go` header and doc comment no longer mention the dropped exits-at-once row.
  - That case is still covered by `TestOpenWindow_RealTmux`'s `ClosesWhenItsCommandExitsAtOnce`.
  - `errors` is still imported and used.
- **F5:** the tier0 twin `listreconcile_test.go:141` already asserts the break-pane order exactly, so the real-tmux row now agrees with it.
- **F6:** the remaining `TestReapSession_CallOrdering_RealTmux` row covers the absent-session error.
- **F8 and F9:** the new header wording matches the file contents. The added summary bullet is consistent with the design-decision bullet above it and with line 22's mention of the probe call order.

Throwaway repositories created: none.

Tool calls made:
1. `grep -n '"kill-server"' *_test.go` in `internal/reedengine`, to look for twins of the F1 wait that my context did not show.
