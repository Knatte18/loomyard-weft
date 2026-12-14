```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths fork's review of the decision record against the code that already runs.

**Paths traced, per decision**

- D1, the release directory and the listener record's new serial field. The listener's `writeRecord` rewrites the whole record from `h.record` (`internal/farmlisten/update.go:56-64`, `state.go`): survives, as long as the serial is kept in `h.record`. `readListener` gives a live flag for the deploy's check that a farm is connected: survives.
- D1/D6, the plugin tree hash over the cache directory. `syncPlugins` and `mirrorFiles` clear and re-copy only tracked files (`tools/deploy/main.go:277-333`). The marketplace lists `ly` alone, and the `ly` cache tree matches `git ls-files plugins/ly`. The account cache `~/.claude-account1/plugins/cache/loomyard` is a symlink to `~/.claude/plugins/cache/loomyard`, so one mirror serves both. Survives.
- D2, the static link flags. `buildCommand` passes one `-ldflags` string and sets `CGO_ENABLED` per program (`tools/deploy/main.go:147-151`), and `otherLymBinaries` reads Go build info, which a static link keeps. Survives.
- D4, previous binary only a release: `updater.swap` keeps the server's own binary as `lymfarm.previous` (`internal/farmserve/update.go:399-410`). Survives once the decision changes it.
- D4, previous binary only a release: `updater.connected` removes `lymfarm.previous` at a swapped start's first connection (`update.go:365-378`). **Breaks** D4's sentence that the earlier release is kept as previous.
- D4, `restorePrevious` refuses `opts.BuildID` and renames previous back (`update.go:482-495`). Survives only during the swapped start's probes, because of `connected`.
- D4/D5, a release's `lymfarm` failing at a later start-script run (`internal/gatecli/pair.go:756-767`). **Breaks**: nothing drops the release (finding 1).
- D4, a repin clears the refused records. The update record is also what the start script greps for a refused build (`pair.go:724-727`). Survives, with the side effect that a non-release build refused for a failed probe is fetched again.
- D4, the Hello's refused serials, read from the update record capped at `maxRefusedBuilds = 8`, which drops the oldest (`update.go:58, 92-98`). Breaks in the long run: an evicted refused serial is pushed again (finding 3).
- D5, the old update frames to a pre-change farm. `requestUpdate` and `begin` take any hash-matched binary (`internal/farmserve/connection.go:148-177`). After the swap, `connected` removes the non-release previous, which matches D4. Survives.
- D5, the new start script rendered by `renderStartScript` and `renderFarmStartProgram`; `handOff` gives the pairing to a running server. Survives.
- D6, the listener's own drain when its binary is replaced: `listenerDrainCause(binary.Replaced(), …)` in `internal/gatecli/farm.go:188, 324-325`. Every listener on the machine drains once `lym` is renamed, and D6 holds the installing listener's drain end until the lock is released. Survives.
- D6, the targets beside `selfexec.LymBinary` and `selfexec.FarmBinary` (`internal/selfexec/binary.go`) under a dev-stamped binary: the production-stamp condition excludes it. Survives.
- D6, `startFarmOverSSH` with `keepFarmServer` and `pruneFarmServers` re-reads `FarmBinary` at each start, and `update` reads it at each connection (`internal/farmlisten/update.go:25-34`). A renamed `lymfarm` is picked up. Survives.
- D7, `startFarmListener`'s early return on a matching live listener and its `awaitListenerDrain` (`pair.go:543-558`). The old listener also drains on its own through `Replaced`. The replacing start and the self-drain agree. Survives.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md#D4` (with D5). When the release's `lymfarm` fails its probe inside the start script, nothing drops the release, and the farm stays down until someone fixes it by hand.
   - D4 says that when the release's `lymfarm` fails and no earlier release is kept, "the farm drops the failed release and holds none", so its next start bootstraps.
   - In the start-script path, such as after a farm reboot or a changed farm package set, the installed server's probe fails inside `startScriptRun` before any `lymfarm` runs (`internal/gatecli/pair.go:756-760`). No `lymfarm` records the refusal or drops the release.
   - D5 says that while the farm holds a release the script "runs the installed server, or the previous one, and fetches nothing" (decision-record D5). So the script falls through and stops.
   - With no server running, no listener can push a newer release. The farm stays down with no way forward.
   - The previous binary is often already gone: `updater.connected` removes `lymfarm.previous` at a swapped start's first connection (`internal/farmserve/update.go:365-378`).
   - This came in with the round-1 F4 fix, in D4's changed hunk.
2. LOW, consistency, `_lym/discussion/decision-record.md#D4`. D4 says the farm keeps the running release's `lymfarm` "as previous, with that release's record", and that `restorePrevious` and the start script's fallback then "bring back only a release, and the farm then holds that earlier release again". `updater.connected` deletes `lymfarm.previous` at the first connection after every swapped start (`update.go:365-378`). The previous release therefore exists only until the new server first connects, and the record does not say so.
3. LOW, design, `_lym/discussion/decision-record.md#D4`. D4 keeps refused releases' serials "in the farm's existing update record", which keeps at most `maxRefusedBuilds = 8` entries and drops the oldest (`update.go:58, 92-98`). An evicted refused serial leaves the Hello's refused list, and every linked listener holding that release pushes it whole again. This weakens the claim that a refused release is never pushed again.

Tool calls:
1. `.claude-plugin/marketplace.json` and the `ly` plugin cache listing: to check whether the cache tree that D1/D6 hash holds only tracked files; the context had only `syncPlugins`.
2. A diff of the tracked `plugins/ly` files against the cache tree: to confirm that the tree hash over the cache directory settles.
3. The `~/.claude-account1` plugin cache and whether it is linked: to check whether a second account's cache is a separate copy that the mirror would miss.

No throwaway repository created.
