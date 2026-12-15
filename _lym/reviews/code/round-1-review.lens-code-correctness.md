```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the committed diff, each changed function and branch run on concrete inputs.

## List: function or branch, case run, result

**`ConfigReader`** (`watcher_config.go`)
- First call, `lastGood` nil: it loads. Correct.
- No layer applies (neither anchor nor board): `LoadConfig` errors at each call. Correct.
- All layer files absent: zero stamps, template loaded once, then unchanged. Correct.
- 120000/160000 changed to 200000/250000, same file size: the atomic replace gives a new mtime, so it reloads. Correct.
- Write between the stat and the load: the old stamp is kept, so the next call loads again. Correct.
- Invalid YAML: error, `lastGood` unchanged, retried at each call. Correct.
- Broken file put back with its exact old stamp: reads as unchanged, no error, and the config held is the right one. Correct.
- Layer file absent or half-written at the poll: the template value loads as a good config. See finding 2.
- `.env` value changed, layer file unchanged: not loaded. See finding 3.
- Poll interval below the floor at watcher start: warned twice. See finding 4.

**`WatchConfig` and `refreshConfig`**
- `read` nil: no-op. Correct.
- Read error: one Warn, then Debug. The thresholds of the held config are still recorded, and there is no tick error. Correct.
- Error, then good: `Recover` logs, and the config is taken up. Correct.
- Loaded but equal config: no log and no save. Correct.
- `save` fails: the tick errors with `w.cfg` already new; the next tick reloads the state, sees the difference and saves again. Correct.
- State bound to another strand: `errStrandReplaced`, which `Tick` turns into no error. Correct.
- Thresholds of 0 or below: the accessors floor them, so a recorded value is always positive. Correct.

**`tick` placement**
- The refresh runs before the pause handling, the restarts and the trigger choice, so every threshold read in `tickIdle` sees the new config. Correct.
- `initCursor` gets the updated `st`. Correct.
- The `strandNotLive` relaunch skips the refresh, so it uses the config of the last live tick, about one poll old. Acceptable.

**`recordExit`**
- Empty reason zeroes both thresholds; a non-empty reason keeps them, and status hides them once the lock is free. Correct.

**`statusFields`**
- No watcher live: null. Live with 0 recorded: null. Live with values: printed. Correct.

**`watch.go` closure**
- Not loaded or failed: `c.cfg` is kept. Loaded: `c.cfg` is replaced on the tick goroutine, and the signal goroutine never reads it. Correct.

**`unpausedSince`**
- Moved unchanged: nil pause, unreadable record and normal record behave as before. Correct.

**Status help text**
- Run with a config that does not load: wrong. See finding 1.

## Findings

1. **MEDIUM, design. `internal/orchcli/status.go:184-185`**
   - Summary: the new help says "a lasting difference means its config does not load", but status can never print a difference in that case.
   - `lym orch status` runs `wireCLI` first, which calls the same `LoadConfig` on the same dirs and returns its error. The pre-run then aborts, so a config that does not load gives an error envelope with no thresholds.
   - A lasting difference that can be printed has another cause, such as a `.env` or process environment value, or a watcher whose ticks do not reach the refresh. The help sends the operator to the wrong cause.
   - Evidence: `internal/orchcli/cli.go:271-274`, the `PersistentPreRunE` `fail` path in `commandOf`, `internal/orchengine/watcher_config.go:75-92`.
   - Fix: drop the clause, or name a cause that can occur.

2. **LOW, design. `internal/orchengine/watcher_config.go:46-58`**
   - Summary: a layer file missing or empty for an instant is taken up as a good config with template thresholds.
   - Case: configured cap 250000, context 220000, orch idle past the grace. A poll that lands while a non-atomic writer, such as a git checkout of the Bolt branch, has `orch.yaml` unlinked stamps it zero. `LoadOrTemplate` then returns the template's 200000, and that tick can start an unwanted hard cycle.
   - The next poll corrects the config, but not the started cycle.
   - lym's own config writes are atomic, so the window is small. I inferred it from the code and did not reproduce it.
   - Evidence: `internal/configengine/config.go:184-249`, `internal/configengine/layers.go:616-619`, `internal/orchengine/watcher.go:966`.

3. **LOW, design. `internal/orchengine/watcher_config.go:40-53`**
   - Summary: a threshold taken from the anchor's `.env` still goes stale in a running watcher, the same symptom as the issue.
   - The loader expands the merged document from `.env`, but the reader stamps only the layer files.
   - The change description states this limit under "Check by hand", so it is disclosed. Adding the `.env` path to the stamped files would close it; the process environment cannot change under a running watcher.
   - Evidence: `internal/configengine/config.go:292` and `:396-404`, `internal/envsource/envsource.go:29`.

4. **NIT, consistency. `internal/orchengine/watcher_config.go:50-53`**
   - Summary: the reader's first call always loads, right after `wireCLI` loaded the same config, so a poll interval below the floor is warned twice at each watcher start.
   - `template.yaml` promises "one warning" for that key.
   - Evidence: `internal/orchcli/cli.go:271`, the floor warning in `LoadConfig` in `internal/orchengine/config.go`, `poll_interval_ms` in `internal/orchengine/template.yaml`.

## Tool calls

1. `internal/orchcli/cli.go:150-256`: whether status reaches its output when the config does not load; my context held only the body of `wireCLI` from line 255.
2. `internal/envsource` `Build`: what a config load expands from; my context held only the call to it.

No throwaway repository was created.
