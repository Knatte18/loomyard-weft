# Let a running orch watcher take up a changed orch.yaml

The orch watcher loaded `orch.yaml` once, when its process started, and kept that copy for its whole life.
After `threshold_tokens` and `soft_threshold_tokens` were raised, a running watcher went on asking for context cycles at the old values.
`lym orch status` loads the file at each call, so it printed the new values and the change looked applied.

Closes #464

## What changes

- **The watcher follows its config.**
  `orchengine.ConfigReader` (new, `internal/orchengine/watcher_config.go`) stats the config's layer files and loads the config again when one changed.
  `Watcher.WatchConfig` hands the reader to the watcher, which calls it once per tick, before it decides anything about a cycle.
  The watcher replaces its whole config, so every key it reads follows the file, not only the thresholds.
- **The watcher's own relaunches of the orch use the current config too.**
  `orchcli`'s watch verb copies each loaded config onto the receiver the relaunch closures read.
- **`lym orch status` prints the thresholds the watcher acts on,** as `watcher_soft_threshold_tokens` and `watcher_threshold_tokens`, beside the configured ones.
  The watcher records them in its state file (`State.WatcherSoftThresholdTokens`, `State.WatcherThresholdTokens`).
  Both are null while no watcher is live, or before a new watcher's first tick over a live strand.
  A new watcher clears the values an earlier one left when it records itself as running.
- **The overview's orch line draws the thresholds the running watcher recorded.**
  It falls back to the configured thresholds when the watcher has exited or recorded none.
  A watcher killed without an exit record leaves its last thresholds drawn.

## Design decisions

- **Stat first, load on change.**
  Loading parses every layer, so a poll that loads only after a layer file changed keeps the per-tick cost to a stat of each file.
- **A config that does not load changes nothing.**
  The watcher keeps the config it has, logs the failure once, tries again at each tick and logs the recovery.
  It is no tick error, so a broken file never ends the watcher.
- **A cycle already running keeps its mode and trigger,** which are in the state file; it goes on under the new timeouts.
- **No restart notice in `lym config orch`.**
  It was suggested as a stopgap until the watcher reads its config again, which it now does.
- **The watch verb sleeps through `c.sleep`,** not `time.Sleep` directly, so a test can run the loop without waiting.
- **`unpausedSince` moves from `watcher.go` to `pause.go`,** unchanged, beside the rest of the pause-record reading.
  It keeps `watcher.go` below its recorded length in `filelength_test.go`.

## Not addressed

- A `defer` reply to a hard cycle request is still ignored, while `lym creel post --reply <id> defer` answers `ok: true`.
  The orch so believes the cycle is deferred until it times out.
  Telling the orch its defer was refused is left to separate work.

## Check by hand

- A watcher started from an older binary follows config changes only once it runs the new binary.
- `c.cfg` in the watch verb is assigned from the config reader that the watcher polls; check that no other goroutine reads it concurrently.
- The refused `defer` reply above stays silent to the orch.

## Merge danger

**Door:** two-way
**Blast radius:** orch
