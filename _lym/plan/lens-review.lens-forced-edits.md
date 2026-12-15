```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits — what the cards' changes force outside the members they name.

1. **BLOCKING** — Card 7, server pairing identity. Two peers that pair hubs sharing a short name still collide in the scheduler.
   - `internal/farmserve/connection.go:97` builds the scheduler caller as `fmt.Sprintf("%s#%d", d.hub, d.connections)`, and `internal/farmserve/dial.go:60` sets `hub: pairing.Hub`. Each dialer counts connections from 1, so two `<peer>--hub` dialers both make the caller `hub#1`.
   - `leaseKey{caller, runID}` (`internal/farmserve/scheduler.go:20`) then lets one peer's `release` or `cancel` free the other peer's grant.
   - The same collision hits the tree and build stores: `internal/farmserve/dial.go:64-65` keys `newTreeStore` and `newBuildStore` by `pairing.Hub`, so two peers' hubs of one name share stores.
   - Card 7 claims the pairings "stand side by side" but lists neither `internal/farmserve#newDialer` nor a change to the caller in `dialer.serveRuns`.
   - Fix: key `dialer.hub` (or a new `dialer.key`) by `pairingKey`, and list `internal/farmserve#newDialer`.

2. **BLOCKING** — Card 9 drops the one-farm rule, which breaks the machine-wide destination pick.
   - Once `writeFarmMachineSetup` stops dropping the hub from other records, a hub re-paired with a second farm stays listed in both.
   - `pairedFarmDestination` (`internal/gatecli/farmmachine.go:167-200`) then refuses with "2 farm machines are paired with this machine".
   - Its callers break with it:
     - `runFarmPair` (`internal/gatecli/pair.go:207`) refuses every hub whose `gate.farm.ssh` is empty.
     - `joinFarmInBackground` (`internal/gatecli/farmssh.go:722`) feeds `farmcore.JoinFacts.MachinePaired`, so the background pairing stops for good.
   - No card lists `internal/gatecli#pairedFarmDestination`, `internal/gatecli#joinFarmInBackground`, or the doc comment of `farmcore#JoinFacts.MachinePaired` / `farmcore#JoinDue` ("paired with one farm machine").
   - `TestWriteFarmMachineSetup`'s own checks at `internal/gatecli/farm_test.go:773-789` also change meaning: "after every hub left the first farm machine" no longer happens after a re-pair. Card 9 names only the re-pair step at :768-770.

3. **MEDIUM** — Card 9, the one-farm rule's other readers.
   - `hubFarmMachines` now returns several machines for one hub. That reaches:
     - `FarmBarLine` (`internal/gatecli/farmthrottle.go:383-399`), whose `throttleOf(paired)` now runs over every machine.
     - `setFarmThrottle` / `pickFarmMachine` (`internal/gatecli/farmthrottle.go:556-563`).
     - The verb's help text at `internal/gatecli/farmthrottle.go:481`: "inside a hub paired with one it names that hub's".
   - Their tests are `TestPickFarmMachine` (`internal/gatecli/farmthrottle_test.go:37`) and `TestFarmMachines_ListsEveryMachineWithItsPairingOfTheHub` (`:73`).
   - No card lists any of these or says what an unnamed pick does for a hub with two machines.

4. **MEDIUM** — Card 7, re-sign of `scheduler.request`. `internal/farmserve/connection_test.go:110` is a caller outside the listed set.
   - It lives in `TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`, which is listed, so that call is covered.
   - `connection_test.go` is package `farmserve`, but the card does not say the test's hand-built `connection`/`dialer` needs no peer or policy. Under card 7's `requestLease` admission with an empty `PolicyFile`, such a hand-built connection is refused if the test goes through `requestLease`. At :110 the test calls `sched.request` directly, so this is LOW in effect.
   - `newLeasedSession` (`internal/farmserve/runsession_integration_linux_test.go:58`) is listed. No gap there.

5. **MEDIUM** — Card 9, docs and help that describe `gate.farm.ssh`, one farm machine, or pairing but are not listed:
   - `internal/gatecli/farmdoc.go:14` and `:97`: pair takes the destination of "one farm machine's record".
   - `internal/gatecli/farmdoc.go:107` and `:110`: `lym gate farm start` now also refuses on a barred peer.
   - `internal/gateslot/doc.go:83`. Card 2 extends `doc.go`'s Config section only.
   - `docs/overview.md:1293`: `gate.farm.ssh` and the new `gate.farm.peers`. Also no line names the new `lym peer` subtree or `internal/peerengine`/`internal/peercli` in overview's package tree, near `:325`.
   - `internal/hubview/templates/farm.html:5,58`: "No farm machine is paired…".
   - `docs/gate-farm.md` is listed, but only its "one farm machine at a time" passage is named. Its `:24`, `:111` and `:223` describe `gate.farm.ssh` alone as the route.

6. **MEDIUM** — Card 7, protocol and docs for the farm side.
   - The `checkServable` refusal text at `internal/farmserve/pairings.go:33-34` stays, but the doc comment of `loadPairings` (`:57`) changes behaviour and is listed. No gap there.
   - The `readStoredPairing` warning text at `internal/farmserve/pairings.go:67` ("running `lym gate farm pair`… replaces it") is unlisted. It stays true.
   - `PATTERN-gate-farm`'s background says `TestFarmRunRoute` holds an allowed list of the packages taking part in the route. Card 7 makes `internal/farmserve` and `internal/testkit/farmkit` import the new `internal/peerengine`, and card 9 makes `internal/gatecli` read it.
   - Whether `TestFarmRunRoute`'s list constrains importers of `farmwire` only, or of the route generally, was not read. If peerengine is to import farmwire, that list is a forced edit no card lists.

7. **LOW** — Card 1 and card 3, the command tree.
   - `PATTERN-cli-cobra`'s Package naming section lists every cli module that imports beyond its own engine.
   - `peercli` imports `gateslot`, `machinename`, `tenting` and `agentname` beside `peerengine`, the same shape as the listed `machinecli` deviation.
   - No card extends `pattern/PATTERN-cli-cobra.md`. If that list is an exhaustive register, it is a forced edit; if it lists only modules without an engine, there is no gap.

8. **LOW** — Card 6, `BarNoPeer` is inserted at value 2, shifting the later bars.
   - The search found no other `farmcore.Bar*` reader outside `internal/gatecli/farmroute.go`, so there is no gap there.
   - The `Create` line `plan:internal/farmcore#BarNoPeer -> const BarNoPeer Bar = 2` contradicts the iota block in `internal/farmcore/placement.go:9-45`. The bar has to go inside that block, an edit of `internal/farmcore#Bar`'s const group, while the `Create` declares a standalone const with a literal. Declared that way, the shifted later values make the Intent's "every later bar's value moves up by one" true only if the const goes inside the iota block.

9. **LOW** — Card 9 / card 10, the test environment. `standalonestate.StateHomeEnv` (`LYM_STATE_HOME`, `internal/standalonestate/standalonestate.go:22`) exists.
   - `callEnv` (`internal/gatecli/farmrun_integration_linux_test.go:400-406`) clears every variable under `envconfig.ReservedPrefix`, which `LYM_STATE_HOME` falls under.
   - So `farmRig.gate`'s added state home must come after `callEnv`'s clearing in the env slice. `mustGate` calls `r.gate(callEnv(), …)`, and the order is not stated.
   - Other tier1 drivers that run `lym gate test` without `farmRig.gate` read the real state home and get no approval:
     - the farmdotnet, farmpython and farmdotnetumask tests;
     - the `rig.runFallbackCase` rows.
   - Card 9 names only `sshPairing` and `farmRig.gate`. The fixture tests' own env builders were not read.

Tool calls beyond context:
- One grep batch for `scheduler.request`/`report` callers, `farmcore.Bar` readers, protocol-14 literals, test package clauses and `pairedFarmDestination`/`hubFarmMachines` users. The pre-read had no caller sets for the re-signed and rule-changed members.
- One batch for the enclosing tests of the request calls, the `serve_test` package, `StateHomeEnv`, `runTest`/`execution`, `pairing.Hub` uses, goldens, glossary tests and the `gate.farm.ssh`/one-farm doc lines. These are needed to check glyphs and unlisted describers.
- One read of the `farmthrottle.go` bar line and throttle pick, and the `farmssh.go` join check. These are needed to judge what removing the one-farm rule breaks.
