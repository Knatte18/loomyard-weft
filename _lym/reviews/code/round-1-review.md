---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/configengine/set.go:146
    summary: An Unset that removes a file's last key writes a zero-length layer file that stays on disk, and the listener's new empty-file guard then keeps its last config on every reread, so a real gate.farm.enabled false or a changed gate.farm.listen never drains it.
    fix: "In `Unset` (internal/configengine/set.go:142-146), when `yamlengine.RemoveKeys` returns no bytes, write a comment-only document in place of the empty one, so no configengine write leaves a zero-length layer file. Write `SparseBaseHeader` (internal/configengine/config.go:112) when `layer == BaseLayer(dirs, spec) && sparseBase(dirs, spec)`, and otherwise a one-line comment held in a new named constant in configengine. Never delete the file: PATTERN-config-layers allows only Seed-Child and reconcile to remove a local file. Add a `TestSet` row that unsets the only key of a machine or local file and asserts the file exists and its text is not whitespace-only. Add a `TestRereadListenerConfig` row with a comment-only machine file and a hub file holding `farm.enabled: false`, asserting `Enabled` false. Unverified: that the strict `configengine.Load` and `ValidateMachine`/`ValidateLocal` accept a comment-only upper-layer file. `ValidateMachine` and `ValidateLocal` return nil for zero leaf paths (internal/configengine/layers.go:279, 344), but the load path was not read."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farm.go:178
    summary: The empty-file check and gateslot.LoadConfig read each file separately, so a file truncated between the two reads still loads as the template and drains the listener.
    fix: "In `rereadListenerConfig`, run the empty-file loop over `gateslot.ConfigFiles(dirs)` again after `gateslot.LoadConfig` succeeds, and return `last` when either pass finds an empty or whitespace-only file. Move the loop into a small helper in farm.go that both passes call. The race is only narrowed for writers outside configengine, such as an editor's in-place save; say so in the function's doc comment."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farm_test.go#TestRereadListenerConfig
    summary: No row covers an empty machine-layer gate file, though the guard loops over every file gateslot.ConfigFiles returns; a guard that checked only the hub file would pass every row.
    fix: "Add a row to `TestRereadListenerConfig` with a readable hub file and an empty machine file at `configengine.MachineFile(dirs.Board, configModule)`, asserting `last.Farm`. Give the row struct a `machineFile` field, written only when the row sets it. The machine layer applies only when `Dirs` carries both `Board` and `Anchor`, which the test's `dirs` already does. Unverified: whether `ConfigFiles` needs a `FindBaseDir` under `Anchor` before it lists the machine file; check `configengine.LayerFile` for the machine layer."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/configengine/set_test.go#TestSet
    summary: No TestSet row writes a JSON-entries spec over an existing file, so a revert of setEntries (set.go:171) to os.WriteFile passes every row.
    fix: "Add a `TestSet` row with `jsonEntries: true`, an `existing` file holding one entry and a pair that sets a second one. Assert the merged file with `contains`. The runner's `os.SameFile` check at set_test.go:509 then covers the rename."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/configengine/edit_test.go#TestEdit
    summary: The restore writes in Edit (edit.go:213) and EditPath (edit.go:273) now replace the file through a rename, and no test pins that; a revert to os.WriteFile passes.
    fix: "In the existing `TestEdit` rows for a refused override save and for an empty save over a pre-existing file, os.Stat the file before the call. After it, assert `!os.SameFile(before, after)` beside the existing byte-equality check, with the message used in TestSet. Unverified: the exact names of those rows in edit_test.go, which this review did not read."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farm.go:103
    summary: At listener start an empty or whitespace-only hub gate file loads as the template, and the verb refuses with gate.farm.enabled is false and a way forward to set a key the file may already hold once written.
    fix: "Before the `!cfg.Farm.Enabled` refusal in `runFarmListen`, check each of `gateslot.ConfigFiles(dirs)` for an empty or whitespace-only file, using the helper F2 adds. When one is found, refuse with `gate farm listen: <file> is empty, as while it is being written; way forward: re-run the same command`."
---

### [BLOCKING] Unset leaves a zero-length layer file that freezes the listener's drain check

**Location:** internal/configengine/set.go:146

**Issue:** `yamlengine.RemoveKeys` returns `[]byte{}` once the last key is removed (internal/yamlengine/layers.go:476-477), and `Unset` writes those bytes through `fsx.AtomicWriteBytes`.
`gate.farm.listen` is a machine-category key (internal/gateslot/config.go:203), so a machine file holding only that key is a normal state.
`lym config gate --layer machine --unset farm.listen` then leaves an empty machine file, and `gateslot.ConfigFiles` lists every machine file that exists.
From then on, `rereadListenerConfig` (internal/gatecli/farm.go:179-183) returns `last` on every reread.
The listener never drains for a later `gate.farm.enabled` false in the hub file, nor for the listen address the unset itself changed.
A hub file whose last key is unset ends up the same way, its header dropped.
The board entry asks the listener to keep its last state only for an unreadable config, not for a settled one.
That is the stale config the focus asks about.
The fix sits at the writer: once no configengine write leaves a zero-length file, an empty file can only be a write in progress, which is what the guard assumes.

### [LOW] The empty-file guard races the load it guards

**Location:** internal/gatecli/farm.go:178

**Issue:** `rereadListenerConfig` reads each file once for the emptiness check (farm.go:180), and `gateslot.LoadConfig` then reads it again (farm.go:185).
An in-place truncation that lands between the two reads still loads the template and drains the listener.
After this diff only writers outside configengine, such as an editor's save in `lym config gate`, can truncate in place, so the window is narrow.

### [LOW] No row covers an empty machine file in TestRereadListenerConfig

**Location:** internal/gatecli/farm_test.go#TestRereadListenerConfig

**Issue:** Every row writes only the hub file.
The guard's loop over the machine file is not pinned, and that file is where F1's empty file arises.

### [LOW] setEntries' rename is not pinned by any TestSet row

**Location:** internal/configengine/set_test.go#TestSet

**Issue:** The only `jsonEntries` row (set_test.go:395) is a refused write with no existing file, so the runner's `os.SameFile` assertion never runs for `setEntries`.

### [LOW] The edit restore writes' rename is not pinned

**Location:** internal/configengine/edit_test.go#TestEdit

**Issue:** The only `os.SameFile` assertion in the package is at set_test.go:509, so the two restore writes in edit.go can go back to `os.WriteFile` with no test failing.

### [NIT] The listener's start-up refusal misnames an empty gate file

**Location:** internal/gatecli/farm.go:103

**Issue:** The first read has no last config to keep, so refusing is right.
But a gate file caught empty reads as farm off.
The refusal then tells the operator to set a key that is set once the write completes.

## Consolidation notes

- No fork finding was rejected.
- The lens code-correctness F1's severity of MEDIUM was raised to BLOCKING: an ordinary `lym config --unset` leaves the listener's drain on config changes off until the file next gains content, with nothing to signal it.

## Focus verdicts

- Every config write path goes through `fsx.AtomicWriteBytes`; a grep of non-test configengine files finds no `os.WriteFile`, `os.Create` or `OpenFile` left.
- The atomic write creates a missing parent directory and removes its temp file on a failed rename (internal/fsx/fsx.go:53, 62).
  The mode changes from 0644 to 0600, which the change description states; git records only the exec bit, and other config writers already leave 0600.
  No production code puts a symlink at a config path, so the rename over a link is not a defect.
- The reread keeps the last config for empty, whitespace-only and unparseable files, and reads a real `farm.enabled: false` from a written file (the `AReadableFileIsRead` row); F1 is the case where it keeps a stale config.
- The first read at listener start refuses, which is right with no last config; its message is F6.
- The new tests assert from independent literals and duplicate no existing test; the coverage gaps are F3, F4 and F5.
- The `Root-Cause:` trailer on e540e3925 names the in-place `os.WriteFile`, which the diff removes.
- The doc changes in configengine and gatecli follow the package doc conventions and name no tooling.
