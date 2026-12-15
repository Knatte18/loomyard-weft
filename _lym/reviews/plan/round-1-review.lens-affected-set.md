```yaml
lens: affected-set
outcome: reported
```

Task: affected-set lens. For each change a card makes, find everything that reads or asserts it and check that some card covers it.

**Per change: the set found, and the cards that cover it**

- **Pairing identity `<peer>/<hub>`** (card 7: `storePairing`, `loadPairings`, `newDialer`, `startLocked`, `join`, caller `<key>#<n>`, tree and build stores nested).
  - Set:
    - `internal/farmserve/dial.go:60-65`
    - `serve.go:373,393`
    - `connection.go:97`
    - `handoff.go:82` (notice only)
    - `treestore.go:48` `newTreeStore`
    - `buildstore.go:33` `newBuildStore`
    - **`treestore.go:188` `treeStoreItems`**
    - **`buildstore.go:185` `buildStoreItems`**, which `trim.go:163,168` calls
    - tests: `serve_test.go:255-401`, `connection_test.go:69` (`caller: "hub#1"`), **`buildstore_test.go:60`**, **`trim_test.go:119`**, **`treestore_integration_test.go:134`**, **`internal/gatecli/farmrun_integration_linux_test.go:1083`**
    - the sender-rendered start script and log named by hub alone: `internal/gatecli/farmssh.go:315` (`renderFarmStartProgram`) and `:498`
  - Covered by card 7, except the members in bold and the start-script naming. No card covers those.
- **Hand-built pairings must name peer and origin.** Sites: `farmkit.Pairing`, `serve_test.go` `pairingJSON`, `handoff_integration_linux_test.go` `startSecond`, `update_integration_linux_test.go` `handPairing`, `pair_integration_linux_test.go` `newStartScriptRig` and `TestStartScript`, `farm_test.go` (`newFarmPairing`), `farmwire/pairing_test.go`. All covered by cards 5, 7 and 9.
- **`-test-policy` reaching every test server.** The `ProbeFlags` callers in the farmserve, farmlisten and gatecli integration tests (`farmkit.go:296`, `probe_integration`, `handoff_integration`, `update_integration`, `ramroot_integration`, `farmrun_integration`, `farm_integration`, `pair_integration`, `server_linux_test.go:45`) all go through `farmkit.ProbeFlags`. Covered by card 7. The probe mode shares the flag parse, as card 7 states.
- **Queue report `Slots` becomes the peer's cap, and `Refusal` is added.** Readers:
  - `farmlisten/accept.go:190`: card 8 covers it.
  - `gatecli/farmroute.go:95-98` `listenerLeaser.Farm`, whose pre-report fallback takes the Hello's `farm.Slots`: no card.
  - `gatecli/farmssh.go:506` `offersSlots` (Hello slots): no card.
  - `hubview/gateruns.go:199`: display only, so no change is forced.
- **`ProtocolVersion` 14 → 15.** Readers: `farmlisten/state.go:159` `DownReason`; tests read the constant. Covered by card 5.
- **`BarNoPeer` shifting the `Bar` values.** Readers: `gatecli/farmroute.go`, `farmcore/placement_test.go`. Covered by cards 6 and 9.
- **`cfg.Farm.SSH` replaced by the chosen peer.** Readers:
  - `gatecli/run.go:225`
  - `farm.go:326,405-408`
  - `pair.go:206-353`
  - `farmssh.go:468-500,595,759`
  
  All lie in functions card 9 routes through `choosePeerFarm` (`runTest`, `runFarmListen`, `runFarmPair`, `runFarmStart`, `startFarmOverSSH`, `startFarmInBackground`). Covered.
- **One-farm rule removed.** Sites:
  - `gatecli/farmmachine.go:105-142`
  - `farmdoc.go`
  - `docs/gate-farm.md`
  - `farm_test.go:708-781`
  - `hubview/gateruns.go:200`: this one is about the listener, so it stays true.
  
  Covered by card 9.
- **`newFarmPairing` signature.** Callers: `farmssh.go:472`, `farm_test.go:539`. Covered by card 9.

**Findings**

1. **BLOCKING · design · `_lym/plan/07-farm-server-policy.md` (Pairings paragraph).** Card 7 nests the tree and build stores as `<peer>/<hub>`, but it does not list the trim walks that assume one hub directory per top-level entry.
   - `treeStoreItems` (`internal/farmserve/treestore.go:188-210`) takes each entry under `trees/` as one store and reads its list at `<entry>/FarmTreeListName`. Under nesting, a whole peer directory, holding every hub store of that peer, becomes one trim item and is removed whole. That includes stores a granted lease relies on.
   - `buildStoreItems` (`internal/farmserve/buildstore.go:185-200`) reads hubs then builds at two levels, so each `<peer>/<hub>` directory becomes one "kept build".
   - Tests the card misses: `buildstore_test.go:60`, `trim_test.go:119`, `treestore_integration_test.go:134` and `internal/gatecli/farmrun_integration_linux_test.go:1083`. The last one globs `trees/*/FarmTreeListName` and finds nothing under nesting.
   - Fix: add `internal/farmserve#treeStoreItems`, `internal/farmserve#buildStoreItems` and those tests to card 7's Edit list, and walk the `<peer>/<hub>` level.

2. **MEDIUM · design · `_lym/plan/09-sender-peer-routing.md`.** The overview's "Server pairing identity" decision rests on two peers pairing hubs with one short name. Yet the farm-side start script and its log are still named by hub alone: `renderFarmStartProgram` writes `<InstallDir>/<FarmStartScriptPrefix><hub>` (`internal/gatecli/farmssh.go:315`), and `startFarmOverSSH` names its log the same way (`:498`). Two peers starting a hub of one short name overwrite each other's start script, which carries that peer's pairing token, and share one log. No card lists `renderFarmStartProgram`. Fix: name the script and log by peer and hub in card 9.

3. **LOW · consistency · `_lym/plan/07-farm-server-policy.md` (Queue report paragraph).** Card 7 caps only the queue report's `Slots`. The Hello keeps the whole pool (`internal/farmserve/dial.go:195` `state.Slots = d.opts.Slots`), and two sender readers use it:
   - `listenerLeaser.Farm`'s fallback before the first queue report (`internal/gatecli/farmroute.go:95`), so the `auto` chooser sees the whole pool until the first report arrives;
   - `offersSlots` (`internal/gatecli/farmssh.go:506`).
   
   D4 asks that a peer's chooser weigh only the slots it can get, and no card states how these readers treat the peer cap.

**Tool calls**
1. Grepped the `Farm.SSH` readers, scheduler callers, hub-keyed sites and pairings-dir users. The manifest had read only the gatecli functions, not every reader.
2. Read the treestore and buildstore constructors, `buildStoreItems`, the handoff notice and the one-farm text sites. The manifest did not cover the store layout walkers.
3. Grepped the trim item callers, `farmkit.Pairing` and `ProbeFlags` callers, `newFarmPairing` callers, pairing literals and caller-string asserts. These are the test and fixture readers outside the manifest.
4. Mapped each pairing literal to its enclosing function, read `treeStoreItems`, and checked the `Queue` writers and the docs naming the farm ssh key. This confirmed which hand-built pairings the card covers and how the tree trim walk works.

No throwaway repositories created.
