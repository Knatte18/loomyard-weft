```yaml
lens: fix-affected-set
outcome: reported
```

Set check for F3 and F8, searched with one grep each.

**F3, store layout (MEDIUM).** Card 7's Edit list misses two sites that build the per-hub store path.
- `internal/farmserve/treestore.go:49` and `internal/farmserve/buildstore.go:34` build `root/<store dir>/<hub>` from one name. Card 7's Intent says the stores take the key's two names as nested directories, but neither constructor is in the Edit list.
- The named sites are covered: `treeStoreItems`, `buildStoreItems`, the three tests, and the `trees/*/` glob in `farmRig.seeTheWorktree`.
- `trim.go:163` and `trim.go:168` only call the walkers, so they need no edit.
- `ramroot.go`, `serve.go` and `namespace_integration_linux_test.go` use the top-level store directories only, so they are unaffected.

**F8, start-script name (MEDIUM).** Card 9 covers two of the five places that name the script by hub alone.
- Covered: `farmssh.go:315` (`renderFarmStartProgram`) and `farmssh.go:498` (`startFarmOverSSH`'s log path).
- Missed: `internal/gatecli/pair.go:953` builds `scriptPath` as `FarmStartScriptPrefix+pairing.Hub`. It likely writes the script, so it would stay named by hub alone.
- Missed: `internal/gatecli/pair_integration_linux_test.go:123` (script) and `:631` (log) read the files by hub name. Both break once the name carries the peer.
- None of these three is in card 9's Edit list or Intent.

**F1, ProbeFlags callers.** No finding. Every caller in the earlier grep passes `-test-root` (update and handoff tests, `probe_integration` via `testFlags` and line 179, `ramroot` script, `pair_integration:133`, `farmlisten:45`, and the `farmrun` and `farm_integration` argv). Card 7's claim holds.

**Left unchecked:** F2's policy-site set (other `gatecli` rigs that start servers apart from `startServer`) and F4/F7's call sites.

Tool calls: 2 greps. The store-directory grep found every user of `FarmTreeStoreDirName` and `FarmBuildStoreDirName`. The script-prefix grep found every user of `FarmStartScriptPrefix` and `FarmStartLogSuffix`. My context held neither set. No throwaway repository created.
