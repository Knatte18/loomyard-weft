```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes on a concrete input and found no correctness defect.

**Each function or branch, the case run, and the result:**

- **`switchedByGateFormat`, no hub `gate.yaml`.**
  Case: `Dirs{Board: <empty dir>}`.
  `LoadConfig` stats `files[0]`, finds it absent and returns `ErrConfigAbsent` (`internal/gateslot/config.go:344-348`).
  The empty `case` exits the switch and `format(base)` runs.
  The step formats, which matches "on by default". Correct.
- **`switchedByGateFormat`, base file without a `format` key.**
  Case: `slots: 2`, or a sparse hub base holding only `SparseBaseHeader`.
  `configengine.load` fills template keys the merge lacks, through `yamlengine.FillMissing` (`internal/configengine/config.go:266`).
  The template now carries `format: true`, so `decodeConfig` sets `Format` to true and the step formats.
  Without the template line, the zero value would turn the step off silently; the template line and the `KeyOnByDefault` row both cover this. Correct.
- **`switchedByGateFormat`, `format: false`.**
  `cfg.Format` is false, so it returns `nil, nil`.
  `formatArrival.run` gets no notes and no error, `tell` posts nothing, the gate runs, and no formatting commit is made. Correct.
- **`switchedByGateFormat`, load refused.**
  Case: `slots: 0`, refused at `config.go:462`.
  It returns `nil, err` without formatting.
  - At a verify gate, `formatArrival.run` logs a warning and the gate follows; `gateCallSource` meets the same refusal and returns it.
  - After a build row, the error is logged and the Done verdict stands.
  - The error is neither swallowed nor misreported, and no state is left half-written. Correct.
- **`switchedByGateFormat`, a refusal that wraps `ErrConfigAbsent` with `Board` empty.**
  `LoadConfig`'s `Board == ""` branch still wraps `ErrConfigAbsent`, so the step formats, the same as for a hub with no file.
  `formatStepOf` always passes `fabricengine.ConfigDirs(location)`, as the other gate-config sources do (`internal/loomcli/wiring.go:952-954`). Correct.
- **`formatStepOf`.**
  It builds `sourceformat.Step` once at wire time and reads the config at each call, as `gateCallSource` does.
  A key change reaches the next arrival.
  With `step.Run` failing, it returns `report.Notes, err`, the same as before the diff. Correct.
- **`resolveRunID`, with the `fmt` exception removed.**
  Case: `verb="fmt"`, `args=["a.go"]`.
  `runID` would now become `"a.go"`, but no `fmt` verb is registered any more, so the call is an unknown command whatever the run-id is.
  The `insert-card` and `remove-card` rows are unchanged. Correct.
- **`verbActsOnWorktreeFiles`.**
  Case: `"lint-comments"` gives true; `"fmt"` gives false and is unreachable.
  Arming for `lint-comments` is unchanged. Correct.
- **`verbUsesLightweightWiring` and the `AddCommand` list.**
  Removing `"fmt"` from both leaves every other verb's routing as it was. Correct.
- **`gateslot` `Config.Format`, `configFile.Format` and `decodeConfig`.**
  The field is copied straight through.
  `formatKey` is under `CategoryCrossPair`, so the local layer is refused and the hub default and the worktree's tracked file may set it.
  The `TestLoadConfig` row `format: false` decodes to `Format=false`. Correct.
- **`sourceformat.InProcess` removal.**
  The only caller was the removed `planFormat`; grep finds no other.
  `formatInProcess` and the `formatters[kind].source` path the step uses remain (`internal/sourceformat/format.go:127,159`). Correct.
- **`TestSwitchedByGateFormat`.**
  Traced each row through the cases above:
  - `NoGateConfig` and `KeyOnByDefault` expect the stub's note.
  - `KeyFalse` expects nil.
  - `ConfigRefused` expects an error and nil notes.

  The assertions use exact values and match the code paths. Correct.

**Findings:** none.

**Tool calls:**
1. Read `internal/configengine/config.go:206-300`, the sparse-base code and the `LoadConfig` checks in `ConfigFiles` and `slots`.
   My context held only the doc comment of `load`; I needed its body to confirm a sparse hub base gets `format: true` filled from the template and that `slots: 0` refuses.

I created no throwaway repositories.
