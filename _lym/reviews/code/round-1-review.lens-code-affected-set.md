```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I checked everything that calls, reads or asserts it and whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered:**

- **Removal of `dobbyengine.LookupWindowPlacement`** (`internal/dobbyengine/tasksetting.go`):
  - Go callers: the only ones were in `internal/dobbyengine/tasksetting_test.go` (`lookupAsText` at :64 and the window_placement subtest at :208). Both now call `LookupWithSource`. Covered.
  - Non-Go references: a grep of the whole repository, excluding `_lym`, `.lym`, `.scratch` and `.git`, finds no `LookupWindowPlacement` in docs, specs, stencils, fixtures, PATTERN files or a test-only-code allowlist. Covered.
  - Production readers of `beam.window_placement`: `internal/reedcli/placewindowchild.go:202` and `internal/hubgeom/beammodes.go:227` (`readBeamSetting`). Both already go through `LookupWithSource`, so nothing else is forced. Covered.
  - Facts from the deleted doc comment still stated elsewhere:
    - The values `""`, off, same and next: `internal/dobbyengine/config.go:207`.
    - `""` hands over to `desktop.window_placement`: `internal/beamsetting/beamsetting.go:157`.
    - The task's own worktree files never set the key: `internal/dobbyengine/tasksetting.go:43`, `internal/dobbyengine/tasksetting.go:329` and `internal/dobbyengine/doc.go`.
    - A refusal names the place that set the value: the `LookupWithSource` doc at `internal/dobbyengine/tasksetting.go:285`.

    Nothing is lost. Covered.
  - Rules: `pattern/PATTERN-config-layers.md:131` says a per-task setting is read "only `dobbyengine`'s one lookup", which `LookupWithSource` satisfies. PATTERN-test-only-code is the rule the removal answers. Neither needs an edit. Covered.
- **Package doc list in `internal/dobbyengine/doc.go`**: the list now matches the exported lookups, and the new line naming `LookupWithSource` as the reader of `beam.window_placement` matches both production callers. Covered.
- **Test rewrites in `tasksetting_test.go`**: the rows and expected values are unchanged, and `LookupWithSource` returns exactly what the removed wrapper returned (via `lookupTaskSetting`, `tasksetting.go:264-266`). No assertion was widened or dropped. Covered.
- **Commit messages and departures**: one commit, `ac7ab0f32`, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. Its claims match the diff. Covered.
- **Declared PATTERN changes**: the directive declares none. Nothing to check.

Findings: none.

Tool calls:
1. Searched `pattern/`, `PATTERN.md` and `docs/` for window_placement and per-task lookup wording, to check the rule documents describing the reader, which my context lacked.

No throwaway repositories created.
