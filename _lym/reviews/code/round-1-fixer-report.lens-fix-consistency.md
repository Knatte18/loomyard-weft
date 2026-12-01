```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F4 change set for stale twins and sibling disagreements.

**Finding 1 — LOW — `CarryAutonomyFull` doc, `internal/dobbyengine/reinterpret.go:123-124`**
- The doc says every unattended that still decides a worktree's value is flagged with the way forward, and that "a value in a worktree's own file" is one such case.
- After F1, `retiredFlag` gives a worktree-file value (`local` false) a "the reconcile walk of … rewrites it" line with no way forward.
- Only the prime's local value, and a local-file value, still get one.
- The test at `reinterpret_test.go:727` already asserts the new wording, so the doc and the test now disagree.

**Finding 2 — LOW — `moveBeamDefaultsToPrime` doc, `internal/hubreconcile/beamdefaults.go:32-33`**
- The doc says `lines` names each setting moved, dropped or kept, except a prime-set setting that still waits.
- F4 now also leaves out every refused setting while any key waits.
- The doc should say a refused setting's line is returned only on the walk where nothing waits.

**Finding 3 — LOW — F4 has no test**
- Nothing in `hubreconcile` pins the new filtering. That is a coverage gap, not a disagreement. The review did not ask for a test, so I rate it LOW.

**Checked, no finding**
- The `ReinterpretPullRequestModes` and `ReinterpretAutonomyFull` doc comments match the new behaviour.
- `retiredFlag` still gives the required-value and local-file paths their old text.
- The `ReinterpretPerTaskSettings` comment at line 332 concerns retired values, not renamed ones, so it stays correct.

No throwaway repositories created.

Tool calls: 1. I ran a grep for the old wording ("only the hub file is rewritten", "a value in a worktree's own file", "stops loading there") in non-test `.go` and `.md` files, because the fixer's edits do not show every twin comment.
