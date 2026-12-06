```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with a concrete input.

**List (function or branch, case run, verdict):**

1. `recordedHubAccountDirs` early return, outside an area. Production `areaDir` is `areaengine.EngineConfigDir` (`claudeengine.go:99,110`). It calls `HostProc().Self()`, gets inside=false and returns `"", false, nil` (`env.go:150-152`). `areaConfigDir` passes that on (`accountenv.go:249-253`), the guard falls through, and the hub-record read runs as before. **Correct.**
2. `recordedHubAccountDirs` early return, inside an area with a valid `AreaDirEnv`. `EngineConfigDir` returns inside=true and nil, and the function returns `nil, nil`. `hubregistry.Open` is not called. **Correct.**
3. `recordedHubAccountDirs` early return, inside an area with `AreaDirEnv` empty or not clean. `EngineConfigDir` returns `"", true, err` (`env.go:156`). `areaConfigDir` wraps it as "claudeengine: resolve the area's Claude config directory: …" (`accountenv.go:251`), so `accountUsage` now fails. The old code also failed in an area, on the other hubs' lock (the board entry's own error). A launch in that state also fails in `accountLaunch` (`accountenv.go:274-277`), whose error names the same way forward ("start the session from a pane of the area"). The prefix says "Claude config directory" for a usage read, but the cause and the way forward are carried through, nothing is swallowed and no state is written. **Correct; the wording is noted only.**
4. `recordedHubAccountDirs` early return, `HostProc().Self()` fails. The old code failed the same way through `hubregistry.Open` ("creel: tell whether this process runs inside an area", `hubregistry.go:97`). The new code fails through `areaConfigDir`'s wrap. The error is propagated either way and no state is touched. **Correct.**
5. `recordedHubAccountDirs` early return, `c.areaDir == nil`. `areaConfigDir` returns inside=false (`accountenv.go:242-243`), so the outside path runs. Both production constructors set `areaDir`, so only tests have nil. In the old code the same nil-areaDir test engines took `records.Inside` from the real `/proc`, which is false in a test process, so they agree. **Correct.**
6. Old inside test against new inside test. Old: `records.Inside` came from `areaengine.HostProc().Self()` (`hubregistry.go:94-95`). New: `EngineConfigDir` calls the same `HostProc().Self()` (`env.go:150`). The answers agree in every production session. The one difference is case 3, which now errors where the old code went on to the lock failure. **Correct.**
7. Loop with the `!records.Inside` guard removed. The loop only runs when inside=false, and `records` comes from `hubregistry.Open` in the same process, so `records.Inside` is false there too (same `Self()` source). The old `!records.Inside` branch always ran on that path, so the new unconditional `IsAreaHub` call matches it. The error text "claudeengine: tell whether %s is an area hub: %w" is unchanged. Empty `hubs` returns an empty non-nil slice, as before. **Correct.**
8. `knownHubAccountDirs` inside an area, with `dirs=nil` and own `AccountDir` set. `slices.Contains(nil, own)` is false, so the result is `[own]`. With own `AccountDir` empty the result is nil. **Correct.**
9. `accountUsage` with `hubDirs=[own]`, a machine record with no reading and `HubReadingTaken` false. `takeHubReading` → `newestHubReading` reads `usage/&lt;id&gt;.json` under own and takes its windows or none, then sets `HubReadingTaken` (`machineusage.go:61-76,81-101`). The block merge reads own only. The test's expectations hold: account 1 has no block, account 2 has own's block. **Correct.**
10. `accountUsage` with `hubDirs=nil` (inside an area, own `AccountDir` empty). `newestHubReading` returns nil and `mergeUsage(stored, {Windows: nil})` sets `HubReadingTaken=true`, so the one-time first reading is spent without a hub read. A later read outside the area would not take the per-hub reading again for that account. That consumption is the narrower fix the board entry chose: the other hubs' readings are unreachable inside an area. **Correct per the board entry.**
11. Side effect inside an area: `takeHubReading` marks `HubReadingTaken` on the machine-wide record after reading only own. A later session outside the area no longer adopts another hub's newer per-hub reading for that account. The summary states this loss (summary.md:28), and only the windows are affected: blocks keep being merged from every hub on each read outside the area. **Correct, intended.**

**Findings:** none.

**Tool calls:** none. My inherited context held every definition the cases needed.
