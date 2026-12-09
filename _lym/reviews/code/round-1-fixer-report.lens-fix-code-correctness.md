```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the `applyOrchRules` condition carry, the help-text edit and the new test row.

No findings.

- **Condition carry.**
  - A legacy `When{Tracks:"go.mod"}` takes the `legacyExists` branch, copies `order` and sets `patch.Tracks=&"go.mod"`.
  - `Store.Set` (`store.go:286-289`) then builds `Condition{Tracks:"go.mod"}` for the new entry.
  - A legacy `When` with an empty `Tracks` gives `Tracks=""`, which clears the condition, so the new entry has none.
  - A legacy `When` that carries only `Unknown` keys loses them. `Condition` also holds `Unknown map[string]json.RawMessage` (`condition.go:20-23`), and the fix copies only `Tracks`. The only key `Condition` declares is `tracks`, so nothing the writer produces is lost. This is not a defect.
- **Existing entry.** `exists` is true, so the order and condition carry block is skipped and `patch.Tracks` stays nil. The entry keeps its order and condition, as the doc comment says.
- **Blank text.** The legacy entry is removed first and the new entry is removed or left absent. The change doesn't touch this path.
- **Test.** The red-check output in the transcript shows `LegacyEntryTakenOverWithItsCondition` failing with `entry condition tracks = ""; want "go.mod"` when the carry is broken. The other rows leave `wantTracks` empty, so they assert that no condition appears, and they pass.
- **Callers.** `applyOrchRules` has one caller, in `writeOrchRules`. Its signature is unchanged.

Tool calls: I made 2 further calls and no throwaway repository.
1. `grep` for `type Condition` in `store.go` returned nothing, because the type isn't there.
2. `grep -rn` for it in `internal/heddleengine/` found it in `condition.go`. My context lacked the struct's fields, which I needed to see whether the carry drops any.
