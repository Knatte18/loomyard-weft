```yaml
lens: code-correctness
outcome: reported
```

I reviewed the correctness of every function, branch and error path the diff adds or changes, as the code-correctness lens.

**Cases run, by function or branch**
- `dobbyengine.LookupWithSource`, when nothing sets the key or the chain has no anchors: the template value comes back with `TemplateSource`. Correct.
  When an anchor's local file sets the key, the local-file check against `LocalFile(dir)` holds. Correct.
- `expandEnvMarkers` with the anchor passed in: a value with no `${` passes through unchanged. Correct for worktree values.
  A hub value the walk moved into the prime is now expanded against the prime anchor's `.env` instead of the board dir's (see finding 3).
- `HubDefaultSettings`:
  - Board file absent or empty: `layerValues` returns nil and there are no settings. Correct.
  - Prime file absent: `PrimeSets` is false. Correct.
  - `Dirs{Anchor}` with `LayerWorktree`: `LayerFile` resolves to `ConfigFile(anchor)`, so the prime's own file is read and the local file is excluded. Correct.
  - A null hub value gives `Value` nil, so the key is dropped and not moved. That matches the old lookup, which refused nil.
  - Prime file unparseable: the function returns an error and the whole hub-wide write fails. That is consistent with strict reads elsewhere, so not a finding.
- `MoveHubDefaultsToPrime`:
  - `autonomy: true`, `run_watch: "rows"`, `pull_request: "off"`, `autonomy: "full"` and `window_placement: ""` all round-trip with the same meaning.
  - Quoted `autonomy: "true"` and `autonomy: "on"` do not (finding 1).
  - Non-bool `autonomy: 1` does not either (finding 2).
- `DropHubDefaults`: no settings means a no-op; with settings it removes the keys through `Unset` and keeps `max_runs`. Correct.
- `HubDefaultSetting.MoveLine`: the nil, `PrimeSets` and moved branches each give the right text. Correct.
- `moveBeamDefaultsToPrime`:
  - Mid-merge: returns false with both files untouched. Correct.
  - Set fails: `fail` restores the prime file from the snapshot, removing it if it was absent. Correct.
  - Commit fails before anything lands: restored. Correct.
  - Partial commit (landed but errored): returns an error with no restore. The walk then restores the board's beam.yaml, so the value sits in both files and the next walk only drops it. Correct.
  - Commit succeeds and the drop fails: the error goes to the walk, which restores the board, so the value is in both files. Correct.
  - Prime beam.yaml already holds uncommitted edits: the commit takes the whole file, edits included (finding 5).
- `reconcileHubWide` integration:
  - `beamChanged` adds the beam.yaml rel, deduplicated against `written`. Correct.
  - Notices are mailed only after the board commit lands, so they can disagree with what actually landed (finding 4).
- `refuseDefaultDenied`:
  - `--set autonomy=true` on an absent file: refused, and the rollback removes the file. Correct.
  - A set to the same value the file already holds: passes. Correct per its doc.
  - `after` fails to parse: deferred to the strict load. Correct.
  - Header-only `after`: the map is nil and nothing is refused. Correct.
  - `before` is the template, when the editor path starts on an absent file: the template holds `autonomy: false`, so saving the template unchanged passes and the file keeps `autonomy: false` (finding 6).
- `copyStagedToHub`: the refusal comes before any write, so the board file is untouched. Correct.
- `configsync.withoutDefaultDenied`:
  - Prime holds only per-task keys: the result is empty and becomes the header-only base. Correct.
  - Unparseable document: `sparseSeed`'s strip has already parsed it, so this is unreachable.
- `TaskSettingKeys` replacing the inlined key lists in `LoadConfig` and `CheckLocalValues`: same order and same keys. Correct.

**Findings**

1. **MEDIUM**, class `design`. Location: `internal/dobbyengine/hubdefaults.go:73` (`fmt.Sprint(setting.Value)` into `configengine.Set`).
   The move turns a hub value that every lookup refused into a valid prime value, so the hub's meaning changes.
   - A quoted `autonomy: "true"` or `autonomy: "on"` decodes as a string, and `checkTaskSetting` refuses it (`internal/dobbyengine/config.go:266-274`).
   - The move writes the text `true` or `on`. `scalarSetTag` against the template's `!!bool` leaf returns `!!bool` (`internal/yamlengine/set.go:329-338`), so the prime now holds boolean true.
   - Every task that inherits it now runs with autonomy on, where before its run halted with a refusal.
   - Evidence: `internal/yamlengine/set.go:324-349`, `internal/dobbyengine/config.go:266-274`.
   - Fix: move the YAML node as it is, or keep a value `checkTaskSetting` refuses in the board and flag it in the notice.

2. **LOW**, class `design`. Location: `internal/dobbyengine/hubdefaults.go:73`.
   A hub value of another type is retagged under the template's leaf tag, which can write a prime file that no longer parses. Every later walk would then fail, because `HubDefaultSettings` parses that file.
   - Example: `autonomy: 1`. The text `1` does not decode as bool, parses as `!!int`, and `scalarSetTag` returns `!!bool` (`internal/yamlengine/set.go:344-346`).
   - The scalar `!!bool "1"` likely marshals as `autonomy: !!bool 1`. I did not run this because raw go runs are refused here.
   - If that output fails to decode, `layerValues` on the prime returns `MarkInvalid` (`internal/dobbyengine/hubdefaults.go:108-110`) and the board write fails every walk.
   - Non-scalar values become text such as `map[a:1]`. That is still refused, as the old lookup refused it, but under a different value text.

3. **LOW**, class `design`. Location: `internal/dobbyengine/hubdefaults.go:73` with `internal/dobbyengine/tasksetting.go:114`.
   An envsource marker in a hub value such as `pull_request: "${MODE}"` moves raw.
   - The old lookup expanded it with `envsource.Build(boardDir)`, reading the board dir's `.env`.
   - The new lookup expands it with `envsource.Build(primeAnchor)`, reading the prime's `.env`.
   - A variable defined only in the board dir's `.env` now resolves differently or fails, and the notice does not mention it.
   - Evidence: `internal/envsource/envsource.go:27-29` and the removed `baseDir = dirs.Board` branch in the tasksetting diff.

4. **LOW**, class `design`. Location: `internal/hubreconcile/beamdefaults.go:61-82` with `internal/hubreconcile/walk.go:300-304`.
   The notice can misreport what happened.
   - When the prime commit lands but the hub-wide board commit fails, `notifyReinterpretations` never runs, and the board is restored.
   - The next walk sees `PrimeSets` true and mails "…is dropped from the hub's default file, since the prime's own beam.yaml sets the key".
   - The orch is never told the value moved into the prime, and the dropped line implies the prime's own prior value decided.
   - Evidence: `walk.go` `res, err := bolt.PullThenCommitWritten` returning before `notifyReinterpretations`, and `hubdefaults.go` `MoveLine`.

5. **LOW**, class `design`. Location: `internal/hubreconcile/beamdefaults.go:70`.
   `f.Commit(files, …)` stages and commits the prime's whole beam.yaml as it sits on disk.
   - Uncommitted or staged operator edits to that file are committed under lym's message "move the hub's beam settings into the prime".
   - A detached push follows (`internal/fabricengine/commit.go`, `spawnDetachedPushFn` after the commit lands).
   - Nothing checks that the file is clean before the move.

6. **NIT**, class `design`. Location: `internal/configcli/hubwide.go:504` (`copyStagedToHub`, `current` set to the template when the file is absent).
   With no board beam.yaml, the base the editor stages is `configengine.BaseScaffold`, which may be the sparse header and not the template.
   - If that scaffold were the full template, holding `autonomy: false` and the other per-task keys, `refuseDefaultDenied(current=template, staged)` would pass every unchanged per-task key into the board file.
   - For a sparse hub base the scaffold is the header only, so in practice this passes harmlessly. Treat as unverified.

**Tool calls**
- `grep LayerFile` plus `sed` of `internal/fabricengine/commit.go:138-230`: I needed whether `Dirs{Anchor}` with `LayerWorktree` reads the prime's own file, and whether `Fabric.Commit` pushes and stages the whole file. The manifest had neither.
