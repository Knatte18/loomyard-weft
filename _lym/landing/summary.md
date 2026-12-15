# Let a running orch watcher take up a changed orch.yaml

The orch watcher loaded `orch.yaml` once, when its process started, and kept that copy for its whole life.
After `orch.threshold_tokens` and `orch.soft_threshold_tokens` were raised, a running watcher went on asking for context cycles at the old values.
`lym orch status` loads the file at each call, so it printed the new values and the change looked applied.

## What changes

- **The watcher follows its config.**
  `orchengine.ConfigReader` (new, `internal/orchengine/watcher_config.go`) stats the config's layer files on each poll and loads the config again when one changed.
  The watcher takes the new config up in the same poll, before it decides anything about a cycle.
  This covers every key the watcher reads: both thresholds, the cycle mode, the idle and timeout values and the poll interval.
- **The watcher's own relaunches of the orch use the current config too,**
  so a changed model, effort or remote-control setting applies when the watcher restarts the session.
- **`lym orch status` prints the thresholds the watcher acts on,** as `watcher_soft_threshold_tokens` and `watcher_threshold_tokens`, beside the configured ones.
  The watcher records them in its state file.
  Both are null while no watcher is live, or before a new watcher's first poll.

## Design decisions

- **Stat first, load on change.**
  A load parses every layer and can log, for example when the poll interval is below its floor, so loading on every poll would repeat that line for as long as the watcher runs.
- **A config that does not load changes nothing.**
  The watcher keeps the config it has, warns once, tries again at each poll and logs the recovery.
  It is no poll error, so a broken file never ends the watcher.
- **A cycle already running keeps its mode and trigger,** which are in the state file; it goes on under the new timeouts.
- **No restart notice in `lym config orch`.**
  It was suggested as a stopgap until the watcher reads its config again, which it now does.
- **`unpausedSince` moves from `watcher.go` to `pause.go`,** unchanged, beside the rest of the pause-record reading.
  It keeps `watcher.go` from growing past its recorded length.

## Not addressed

- A `defer` reply to a hard cycle request is still ignored, while `lym creel post --reply` answers `ok: true`.
  The post only confirms delivery, and the watcher reads the reply later, so telling the orch needs a message of its own.

## Check by hand

- A watcher started from an older binary follows config changes only once it runs the new binary.
- A value a layer file takes from the environment or a `.env` file is read again only when a layer file itself changes.

## Merge danger

**Door:** two-way
**Blast radius:** orch
