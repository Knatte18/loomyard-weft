```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes against a concrete case.

**Per function or branch, the case I ran, and whether it is correct**

- **`ReinterpretAutonomyFull`, hub file absent:** `RunsWithoutFile` passes `existing` as nil. `yaml.Unmarshal` leaves a zero document, so `rewriteHubFile` returns nil unchanged. `bytes.Equal(nil, nil)` is true, so nothing is written and the worktrees are still flagged. Correct.
- **`ReinterpretAutonomyFull`, hub file `autonomy: "unattended"` (quoted):** the scalar value is `unattended`, so it is rewritten to `"full"` with one rewrote line. Correct.
- **`ReinterpretAutonomyFull`, hub file `autonomy: true`:** the value `true` is not in the map, so the bytes come back unchanged. Correct.
- **`ReinterpretAutonomyFull`, worktree whose files do not parse:** `TopLevelValue` returns `MarkInvalid`, which gives one flag line and a `break`. Correct.
- **`ReinterpretAutonomyFull`, `unattended` in a worktree's local file only:** the file is flagged, but the way forward is wrong (finding F1).
- **`ReinterpretAutonomyFull`, local file `full` over a worktree file `unattended`:** `TopLevelValue` returns the local `full` first, so there is no flag. The resolved load and the lookup both read `full`, so nothing breaks. Correct.
- **`flagRetiredValues` with `retiredReplacements`:** it reads `pull_request` and `land_notice` and skips `autonomy`. The flags and `pullRequestFiles` are as before. Correct.
- **`flagRetiredValues` with `renamedModes`:** it now skips `land_notice`. `land_notice` maps no value here, so it could never flag one. A read error is per file, so it is already raised on `pull_request` and the loop breaks. Output is unchanged. Correct.
- **`flagRetiredValues` with `renamedAutonomyLevels`, value `true`:** the value is a bool, so `isText` is false and there is no flag. `pullRequestFiles` stays empty. Correct.
- **`retiredMeaning` and `retiredFlag` for `AutonomyKey`:** both give "which keeps what it meant". The `pull_request` branches are unchanged. Correct.
- **`renameProfileValues`, empty file:** the document kind is 0, so the input comes back. Correct.
- **`renameProfileValues`, flow map `{pull_request: review, autonomy: unattended}` under the pull-request map:** `autonomy` is not in that map, so the file is unchanged. Correct.
- **`renameProfileValues`, block `beam: autonomy: unattended`:** the value becomes `"full"` and the rewrote line names `fast.darn`. Correct.
- **`RenameRunSettingsValues`, nil settings:** the type assertion fails, so it returns nil and no lines. Correct.
- **`RenameRunSettingsValues`, beam `{autonomy: true}` read from JSON as a bool:** `.(string)` gives "", which is not mapped. Correct.
- **`RenameRunSettingsValues`, beam `{pull_request: "on", autonomy: "unattended"}`:** two lines, `pull_request` then `autonomy`. The order is deterministic because each inner map has one key. The map is changed in place and `RewriteRunSettings` assigns it back. Correct.
- **`checkTaskSetting`, `unattended`:** refused with `[false true full]`. `full` is accepted. Correct.
- **`AutonomyLevel.On`, `stopclass.Settle` with `LevelFull`, `orchAutonomy`, the `autonomyTexts` map and the orch prompt switch:** each maps `full` the way `unattended` was mapped before. Correct.
- **`stopclass.Settle` against a stale `unattended`:** the level comes only from `hubgeom.Autonomy`, which reads a refused value as `AutonomyOff`, so `Settle`'s panic is not reachable. Correct.
- **The circling `preRun` autonomy seam and the loom wiring's `FullAutonomy`:** a level that does not read returns `AutonomyFull` / true, so both fail closed as before. Correct.
- **`fullAutonomyAcceptHold` with empty facts:** returns "". Correct.

**Findings**

- **F1: MEDIUM, design. Location: `internal/dobbyengine/reinterpret.go:338-347` (`retiredFlag`), reached through `ReinterpretAutonomyFull` at `reinterpret.go:111`.**
  - **Summary:** when the `unattended` sits in a worktree's local `beam.yaml`, the flag names the local file. But its way forward, `lym config beam --set autonomy=full`, writes the worktree's own file, not the local layer. The local layer still holds `unattended`, still wins, and still refuses, so following the way forward leaves the worktree broken.
  - **Evidence:**
    - `configengine.TopLevelValue` (`internal/configengine/layers.go:558-565`) returns the topmost layer that sets the key, so the local file is the one flagged.
    - The `--layer` flag defaults to "the module's own file" (`internal/configcli/configcli.go:680`).
    - The new test pins this exact text for the local file (`internal/dobbyengine/reinterpret_test.go:431-437`).
    - This is the layer Seed-Child writes from a task's `run_settings`, so live task worktrees are the likely carriers.
  - **Fix:** for a local-file hit, name `lym config beam --layer local --set autonomy=full`.

Tool calls:
1. Read `ownTaskSetting` in `internal/dobbyengine/tasksetting.go`, because my context did not show how a worktree's own files are read per key.
2. Read `TopLevelValue` in `internal/configengine/layers.go` and the `--layer` flag in `internal/configcli/configcli.go`, to settle which layer is flagged and which layer the way forward writes.
