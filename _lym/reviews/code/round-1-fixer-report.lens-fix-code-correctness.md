```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the F1–F4 changes. No tool calls were needed.

**Findings**

1. LOW — `internal/hubreconcile/beamdefaults.go`, the new comment above the `slices.DeleteFunc` call.
   - The line "The stamp stays stale while a key waits, so every walk finds a refused value again; its line goes out on the walk that finishes." is about 130 characters. The prose rule caps a line at 119.
   - Split it at the semicolon.

2. LOW — `internal/dobbyengine/reinterpret.go`, two new comment lines.
   - "A renamed value in a worktree's own file is rewritten by the reconcile walk of that worktree, so its line names no way forward." (above `retiredFlag`) is about 128 characters.
   - The first line of the `renamedReplacement` doc comment is about 124 characters.
   - Both break the 120-character limit.

3. LOW — `moveBeamDefaultsToPrime`, the F4 filter has no test.
   - The review's fix did not ask for one, and the hubreconcile tests are not in my context, so I could not check whether one already covers it.
   - Nothing in the changed tests fails if the `DeleteFunc` filter is removed.

**Traced and correct**

- **`retiredFlag` / F1**
  - Input `pull_request: on` in a worktree's own file (`local` false): `renamedReplacement` finds it in `renamedModes()`, so the new line comes out with replacement `review`.
  - A value in the local file keeps the old way-forward line with the `onMeaning` clause.
  - `required`, `all` and `per-task` are not in `renamedValues()`, so they keep the old path.
  - The `CarryAutonomyFull` flag for `file-holder` and the three `ReinterpretPullRequestModes` / `ReinterpretAutonomyFull` rows match the new text.
  - Nothing in `reinterpret.go` or its tests still asserts the old `{worktree}` way-forward wording.
- **`renamedReplacement`** returns the same values the callers already pass in, so no caller changes behaviour beyond the flag text.
- **F4**
  - `slices.Clone` plus `DeleteFunc` leaves the caller's `settings` untouched.
  - The `deferred` result still comes from `len(waiting)`.
  - The early return at line 42 and the other early returns are unaffected.
  - The waiting, non-refused lines survive the filter.
- **F2** — the fixer's own red check shows the new `wantNoLine` assertion fails when `Reported` always returns true.

**Throwaway repositories created:** none.
