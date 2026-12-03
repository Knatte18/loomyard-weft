```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and whether it is correct**

1. **`LookupWindowPlacement` removed** (`internal/dobbyengine/tasksetting.go`, old lines 135-141).
   - Its body was `lookupTaskSetting(chain, WindowPlacementKey)`, and `lookupTaskSetting` (`tasksetting.go:264-267`) is `LookupWithSource` with the source dropped.
   - The removed function had no logic of its own, so removing it changes no result for any input. The value check still runs in `checkTaskSetting` (`tasksetting.go:315` and `:323`).
   - A repo-wide grep (excluding `_lym`, `.lym`, `.scratch`, `.git`) finds no reference left.
   - Correct.

2. **`lookupAsText`, `WindowPlacementKey` branch** (`tasksetting_test.go:64-67`).
   - Case: `key=WindowPlacementKey` with a chain that sets nothing. `LookupWithSource` reaches the template, `checkTaskSetting` returns `""`, and the branch returns `("", nil)` with the source discarded. That matches the old `LookupWindowPlacement` result.
   - Error case: an invalid value in a file. `fileTaskSetting` returns the error, `lookupWithPlace` passes it through (`tasksetting.go:305-307`), and the branch returns `("", err)` (or whatever value went with it). That is the same pair the old function returned. No error is swallowed.
   - Correct.

3. **window_placement subtest call site** (`tasksetting_test.go:208-211`).
   - Case: row `headLocal:"same", beam:"next"`. The head's anchor has `_lym/` and a local file. `readsOwnFiles` is true because the place is not an entry (`tasksetting.go:332`), so `fileTaskSetting` gives `"same"` at index 0. The result is `got="same"`, `err=nil`, which matches the row's `want`.
   - Case: nothing set anywhere. The template gives `""`, which matches `want`.
   - The assertion keeps `err != nil || got != row.want`, so nothing is loosened.
   - The source index is discarded, as the old function discarded it, so no check is dropped.
   - Correct.

4. **`doc.go` text** (`doc.go:337-341`).
   - This is prose with no code path to run.
   - The added claim "LookupWithSource reads it" agrees with `tasksetting.go:286-325` and with the production callers `reedcli/placewindowchild.go:202` and `hubgeom/beammodes.go:227`.
   - Correct.

**Findings**

None.

**Tool calls**

None. My inherited context already held `lookupTaskSetting`, `LookupWithSource`, `lookupWithPlace`, the test spans, the doc, the repo-wide grep and both production callers.

I created no throwaway repository.
