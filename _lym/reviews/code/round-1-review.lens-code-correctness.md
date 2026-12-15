```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `96e4f40fa..HEAD`, read-only.

**List: function or branch, case run, result**

`internal/orchengine/watcher_config.go`
- `ConfigReader`, first call: `lastGood` is nil, so it loads. Correct.
- `ConfigReader`, no applicable layer: `stamps` is empty but non-nil, so `lastGood` is non-nil after the load and the second call reports no change. Correct.
- `ConfigReader`, unchanged files: returns a zero config, false and nil. `refreshConfig` ignores the config when `loaded` is false. Correct.
- `ConfigReader`, write during the load: stamps are taken before the load, so the next call sees a change. Correct.
- `ConfigReader`, load fails (unterminated YAML, or a bad `cycle_mode`): `lastGood` is kept, so every call retries. Restoring the original bytes gives a new mtime and a reload. Restoring the old mtime and size too gives "no change", and the last good config is the right one. Correct.
- `ConfigReader`, stat fails but the file exists (permission): the stamp is zero, the load fails and the error is returned. Correct.
- `ConfigReader`, file absent for one poll: the load succeeds on the template. See F1.
- `refreshConfig`, `read` is nil: no-op. Correct.
- `refreshConfig`, read error on the first tick: `w.cfg` from construction stays, and its thresholds are recorded. Correct.
- `refreshConfig`, read error mid-run: `w.cfg` is unchanged, one Warn per episode, not a tick error. Correct.
- `refreshConfig`, `threshold_tokens: 0`: the accessor floors it to 200000, and that floored value is both recorded and acted on. Correct.
- `refreshConfig`, save fails after the config was taken up: `w.cfg` is already new. The next tick finds the recorded values differ and saves again, so nothing is lost. Correct.
- `refreshConfig`, strand replaced mid-tick: `errStrandReplaced` reaches `Tick`, which answers no error. The next tick records under the new strand. Correct.

`internal/orchengine/watcher.go` and `watchloop.go`
- `tick`, cap raised from 120000 to 1250000 with a reading of 185712: the refresh runs before `tickIdle`, so both the trigger choice and the re-read check use the new cap. Correct.
- `tick`, cap lowered below a known reading: a hard cycle starts with no new turn end. Correct.
- `tick`, hub pause or usage limit standing: the refresh runs before both. Correct.
- `tick`, strand not live: no refresh, so an exit relaunch uses the config of the last tick, at most one poll old. Acceptable.
- `Run`, changed poll interval: `w.cfg.PollInterval()` is read after each tick. Correct.
- `recordExit("")`: zeroes both thresholds, and the first live tick records them again. A non-empty reason leaves them alone. Correct.

`internal/orchengine/pause.go`
- `unpausedSince`, nil pause, unreadable record and normal record: the body is identical to the removed one. Correct.

`internal/orchcli/watch.go`
- `WatchConfig` closure, loaded: `c.cfg` and `w.cfg` take the same value on the same goroutine, so there is no race. Correct.
- `WatchConfig` closure, failed or unchanged: `c.cfg` is untouched. Correct.
- `Run(ctx, c.sleep)`: `wireCLI` sets `c.sleep` to `time.Sleep`, so it is never nil in production. Correct.

`internal/orchcli/status.go`
- `statusFields`, live watcher with recorded values: prints them. Correct.
- `statusFields`, live watcher with zero values, or no live watcher with stale values: prints null for both. Correct.

`internal/battencli/overvieworch.go`
- `overviewLabeledOrchLine`, no exit recorded and values present: draws the recorded values. Correct.
- `overviewLabeledOrchLine`, exit recorded, or nothing recorded: falls back to the told thresholds, or `-` when those are unknown. Correct.
- `overviewLabeledOrchLine`, watcher killed without an exit record: draws its last values, as the doc comment states. Correct as documented.

Tests
- `TestWatcher_FollowsAConfigChangedWhileItRuns`: each write differs in length from the last good one, so every step is detected. With a start-time-only config the second tick would start a hard cycle and `assertNoCalls` would fail. Correct.
- `TestWatch_RecordsTheThresholdsOfTheConfigItLoads`: the first tick records 160000 and the second ends on the missing strand, whose save keeps the value. Correct.

**Findings**

F1
- **Severity:** LOW
- **Class:** design
- **Location:** `internal/orchengine/watcher_config.go`, `ConfigReader`
- **Summary:** A layer file that is briefly absent is taken up as a good config holding the template thresholds, not as a file that does not load.
- **Evidence:**
  - `watcher_config.go:46-51` gives an absent file the zero stamp, which differs from `lastGood` and triggers a load.
  - `configengine/config.go`, `load`, resolves an absent base to the template under `LoadOrTemplate` with no error.
  - `config.go:22-29` sets those defaults at 150000/200000.
- **Case:** The hub is tuned to 200000/250000 and the idle orch reads 220000. A poll lands while git is replacing `orch.yaml` in the Bolt checkout, between the unlink and the create. That tick runs on a hard cap of 200000 and can start a hard cycle the operator's config rules out.
- **Limits:** The next poll reloads the right file, but a started cycle goes on. The window is very short, and I inferred it from how git replaces files; I did not reproduce it. A file deleted on purpose should fall back to the template, so a fix would have to tell the two apart, for example by acting on an absence only when two polls in a row see it.

No other correctness defect found.

**Tool calls:** none. No throwaway repository was created.
