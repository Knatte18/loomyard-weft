```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with a concrete input.

- `orchcli.roleRequests`, real config: for each of the four keys, `settablePerTask` returns true. The motif, loom and drift specs have no hub-only entry for `discussion`, `code`, `notify_parent_on` or `judge_ask_parent`; motif and loom carry a nil `HubOnlyWayForward`, which reads as absent. So `||` short-circuits, `keyOn` never runs, every request is true and no config is read. Correct.
- `settablePerTask`, unregistered module: it returns false. `keyOn` then gets an error from `CheckSettingKey` inside the lookup, logs it at Debug and returns true (fail-open). Correct, as the doc comment states.
- `settablePerTask`, path with no dot (`judge_ask_parent`, `notify_parent_on`): `strings.Cut` returns the whole path as `top`. Correct.
- `keyOn` with each value type the lookup can return:
  - `true` / `false` → true / false.
  - `[]any{"Drift-Verify"}` → true.
  - `[]any{}` → false.
  - `nil` (key absent from the snapshot; `valueAtPath` misses and the lookup returns `nil, nil`) → false.
  - a string → false, which only a malformed config could produce, and strict load refuses that first.
  - a load error → true.
  Correct.
- `orchengine.requestsOf`:
  - nil seam → a map with all four requests true.
  - seam returning a nil or empty map → every lookup reads false, so no pointers.
  - seam missing one request → that request reads false.
  Correct.
- `RenderRoleFile` with `Paths{RolePath: path}` only: `autonomyOf` gives off, so `role-autonomy.md` gets the off column and the levels file the whole table. Every condition value is `"on"`, so all four pointers render. Correct.
- `RenderRoleFile` with every request false: each condition value is `""`. `presentButEmptyBranchMarkers` walks only an `IfNode` that `confidentlyTrue` reports true, so a `""` condition is skipped. No field action sits inside the `if` bodies, so the fill does not refuse, and `missingkey=error` is satisfied because each key is present. The pointer lines are omitted. Correct (`internal/stencil/stencil.go:333-338`).
- `RenderRoleFile`, write failure: the on-demand files are written first, then the role. A failure partway through leaves new on-demand files beside the old role, which still names only files that exist, since every file is always written. No inconsistent state.
- `RenderRoleFile`, level change between renders: `role-autonomy.md`'s text changes, its modification time moves, and `roleFilesChangedSince` asks for a reread on restart. Consistent with the intent.
- `autonomyOf`, nil seam → off. With the `orchPaths` seam, `hubgeom.Autonomy` returns only a value `LookupAutonomy` accepted, or `AutonomyOff` on any failure (`internal/hubgeom/autonomy.go:94-109`, `internal/dobbyengine/tasksetting.go:120-126`). So `Decide` never gets a level outside its constants and never panics. Correct.
- `WithLaunchFacts` refactor: output is the same as before for a nil seam and for each level. Correct.
- `stopclass.RenderActions` refactor onto `rowNames`: same header and rows; text, cell and panic-on-missing-key behaviour are unchanged. Correct.
- `stopclass.RenderActionsAt` at full: rows whose verdict is lym or none are skipped, a held verdict is kept, and a setting cell reads `row.settingKey`. That gives 23 of 45 rows (I counted from `actionTable`). Correct.
- `RenderActionsAt`, missing key name: it panics through `rowNames.name`, as documented. Correct.
- `AutonomyTableAt`: passes the full key map and the level through. Correct.
- `relaunchStrand`, `ResumeContext` and `Watcher.renderRoleFile`: each passes the full `Paths` it holds (`c.paths`, `p`, `w.paths`), so each gets the seams `orchPaths` set. Correct.

Findings: none.

I created no throwaway repository.

Tool calls:
1. `presentButEmptyBranchMarkers` and `confidentlyTrue` in `internal/stencil/stencil.go`: my context held only `FillWith`'s opening, not how an `if` condition holding `""` is handled.
2. `hubgeom.Autonomy` and `stopclass.Decide`: to see whether a level read at render could make `Decide` panic in `RenderActionsAt`.
3. `dobbyengine.LookupAutonomy`: to confirm the level read is validated or falls back to off.
