```yaml
lens: code-affected-set
outcome: reported
```

**Task:** code-affected-set, read-only. I traced what the diff's changes force outside the lines it touches.

## List: per change, the affected set

1. **The watcher follows `orch.yaml` (`ConfigReader`, `WatchConfig`, `refreshConfig`)**
   - Every `w.cfg` reader in `watcher.go`, `watcher_compact.go`, `watcher_reload.go` and `watchloop.go` reads the field at use. Covered.
   - The relaunch readers of `c.cfg` (`orchSpec`, `orchModelChoice`, `launchRemoteControlName`, `remoteControlSessionName`) see the new config through the closure in `watch.go`. Covered.
   - `TestWatch` exits before any tick, so it is unaffected.
   - `doc.go` is updated. The comments in `template.yaml` and `config.go` still hold.
   - `internal/battencli` draws the same thresholds from its own load, made once. **Not covered: finding 1.**
2. **New `State` fields and their reset in `recordExit`**
   - `saveStateForStrand` and `saveCycleStart` write the whole state, so the fields persist.
   - `TestSaveLoadState_RoundTrip` compares against a literal that leaves them zero, and still holds.
   - `PeekState` and `orchview.go` ignore them. `PATTERN-tolerant-records` is met, since writes go through `internal/state`.
3. **New status keys `watcher_soft_threshold_tokens` and `watcher_threshold_tokens`**
   - `TestStatus_Envelope` covers both keys. `smokeStatus` only decodes the envelope.
   - No stencil or doc my search found lists the envelope's keys.
   - The help text is updated, with one wrong claim. **Finding 2.**
4. **`unpausedSince` moved to `pause.go`**
   - Its two callers are in the same package, and `watcher.go` still uses its `pauserecord` import.
   - The ratchet entry of 1213 equals the file's line count, so the check is tightened, not loosened.
5. **Rule documents**
   - `PATTERN-config-layers`: the paths come from `configengine.LayerFile` and the load goes through `LoadConfig`. Other packages call `LayerFile` the same way.
   - `PATTERN-daemon-wakeups` already lists `lym orch watch`, and the diff adds no wake.
   - No PATTERN change is declared, and none is needed.
6. **Stencils:** none changed. None of the search hits in `contracts/stencils/orch` describes when the config is read.
7. **Commit messages:** the `Root-Cause:` trailer names the defect the diff removes. There is no departure or loosened check to explain.

## Findings

**1. MEDIUM, class `consistency`: `internal/battencli/overview.go:875`**
- **Summary:** the beam overview keeps drawing the old thresholds after the watcher has taken up new ones.
- **Evidence:** `newOverviewSource(prime, acting, loadOverviewThresholds(prime), time.Now)` loads the thresholds once, when the source is built. `overview.go:767` then draws every orch line against that stored `s.thresholds`.
- **Why the diff causes it:** before, an overview and a watcher started under the same config both stayed on the old values. Now only the watcher moves, so the overview shows a limit the watcher no longer acts on, the kind of misleading display the issue reports for `lym orch status`.
- **Fix:** draw each orch line from the `WatcherSoftThresholdTokens` and `WatcherThresholdTokens` in the state the overview already polls. Fall back to the loaded config while they are zero.

**2. LOW, class `consistency`: `internal/orchcli/status.go:184-185`**
- **Summary:** the help says "a lasting difference means its config does not load", which is not the only cause.
- **Evidence:** `configengine/config.go:292-297` expands values from the environment and `.env`, while `watcher_config.go` stats only the layer files. A threshold changed through `.env` therefore loads fine in `status` and stays different in the watcher. `_lym/landing/summary.md` states this limit itself under "Check by hand".
- **Fix:** weaken the claim, for example "a lasting difference means the watcher has not taken the config up", within the help's byte cap.

## Tool calls (3 of 6)

1. `state_test.go` round-trip test and the `internal/battencli` threshold uses: my context had the loader, but not its call site or the test body.
2. Repository-wide search for `orch status`, the threshold keys and watcher-restart wording: my context had only a narrower search.
3. `LayerFile` callers, the daemon-wakeups entry, `pauserecord` uses in `watcher.go` and part of `PATTERN-config-layers`: the callers had not been searched, and the pattern output was cut.

I created no throwaway repository.
