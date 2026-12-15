```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **The watcher reloads `orch.yaml` on each tick (`WatchConfig`, `ConfigReader`, `refreshConfig`).**
   - All `w.cfg` readers are covered: `watcher.go`, `watcher_compact.go`, `watcher_reload.go` and the poll sleep at `watchloop.go:227`. They read the field at each use and keep no copy.
   - The relaunch readers of `c.cfg` are covered by the closure at `watch.go:296-303`: `start.go:232,240` and `remotecontrol.go:53,77,86`.
   - `orchengine/doc.go` is updated. `orchcli/doc.go`, `template.yaml` and `docs/overview.md:965` make no start-time-only claim.
   - `PATTERN-daemon-wakeups` holds: no new wake, and the interval is still floored.
   - `PATTERN-config-layers` holds: paths come from `configengine.LayerFile` and loads from `LoadOrTemplate`.
   - No stencil describes config pickup.
2. **New `State` keys `watcher_soft_threshold_tokens` and `watcher_threshold_tokens`.**
   - Writers are covered: `refreshConfig` and `recordExit("")`. The whole-state saves carry them along.
   - `ResetForFreshLaunch` (`state.go:508`) clears `WatcherExit` and keeps the thresholds. The next watcher's `recordExit("")` zeroes them, so the gap is short. No finding.
   - Readers are covered: `statusFields` and the overview line. `beamcli/orchview.go` reads neither key.
   - `PATTERN-tolerant-records` holds: an older binary keeps unknown keys through `internal/state`.
3. **New `lym orch status` fields.**
   - The help text and the `TestStatus_Envelope` rows are covered.
   - No consumer parses the whole envelope strictly. `smoke_live_test.go` and `smoke_cycle_test.go` read other keys.
4. **The overview's orch line prefers the recorded thresholds.**
   - The caller at `overview.go:767`, the function's doc comment and the test row are covered.
   - `battencli/cli.go:104` and `overview.go:817` say the orch config is "loaded once at start". That is still true of the fallback.
   - The change description is not covered (finding 2).
5. **`unpausedSince` moved to `pause.go`.** Same package, so callers are unaffected. `pause.go` is 339 lines. The ratchet entry of 1213 matches `wc -l`, as `PATTERN-file-length` asks.
6. **The watch verb sleeps through `c.sleep`.** Production wires it at `cli.go:354`. Both tests that run `watchCmd` set it.
7. **New tests.** The tier calls and `t.Parallel` are present. `PATTERN-test-stand-ins` is not met in `watch_test.go` (finding 1).
8. **Commit messages and declared PATTERN changes.** The `Root-Cause:` trailer names the real defect. There is no `Pattern-Departure:` trailer, and my directive declares no PATTERN change.

**Findings**

1. **BLOCKING, class `design`, `internal/orchcli/watch_test.go:143`**
   - **Summary:** the new `TestWatch_RecordsTheThresholdsOfTheConfigItLoads` hand-writes `orch.yaml` with `os.WriteFile`. That file is the config of another module, `orchengine`.
   - **Rule:** `pattern/PATTERN-test-stand-ins.md`, "A repository module has no stand-in", says a config file is written "by `configengine.Set` over that module's template" and "The test edits no byte of either." It also says "No change adds a stand-in this rule forbids." No commit carries a `Pattern-Departure:` trailer.
   - **Severity:** it follows the directive's rule that every constraint violation is BLOCKING. The practical harm is small.
   - **Fix:** write the keys with `configengine.Set(fabricengine.ConfigDirs(c.location), orchengine.ConfigSpec(), configengine.LayerWorktree, ...)`. The fixture has no Bolt directory, so the worktree layer is its base layer. `Set` needs the `_lym` directory to exist first (`FindBaseDir`, `set.go:68`), and the test's `MkdirAll` already makes it.
   - **Not affected:** `watcher_config_test.go` writes the same file from inside `orchengine`, its own module.
   - **Evidence:** `internal/orchcli/watch_test.go:139-145`, `internal/configengine/set.go:63-70`.

2. **LOW, class `consistency`, `_lym/landing/summary.md`, "What changes" and "Merge danger"**
   - **Summary:** the change description leaves out a visible change. The overview's orch line now draws the thresholds the watcher recorded instead of the configured ones.
   - **Detail:** the text names only `lym orch status` as showing the watcher's thresholds, and `**Blast radius:** orch` does not cover the `battencli` window.
   - **Fix:** add a bullet for the overview line, including that a watcher killed without an exit record leaves its last thresholds drawn. Widen the blast radius to one word that covers both, such as `hub`.
   - **Evidence:** `internal/battencli/overvieworch.go:149-154`, `internal/battencli/overview.go:767`.

**Tool calls (5)**

1. A grep of docs, patterns and packages for text on orch config, thresholds and pickup. My context held only the files the manifest lists.
2. `PATTERN-daemon-wakeups.md`, `orchengine/template.yaml` and a list of `State` and `LoadConfig` users. The pattern had only been searched by keyword, and the template had not been read.
3. The `orchCLI` fields, `orchcli/doc.go`, the `battencli` overview comments and the orch lines of `docs/overview.md`. None had been read.
4. `beamcli/orchview.go`, plus the users of `WatcherExit` and the callers of `ResetForFreshLaunch`. These are one hop beyond the manifest.
5. `configengine.Set` and its use in tests, to check that finding 1's fix works. It had not been read.

I created no throwaway repository.
