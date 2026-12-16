```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions behind them (lens `code-scope`).

**Changes, and the goal point each traces to**

The goal points come from the board entry's Takes, Delivers and Exports.

| Change | Traces to |
|---|---|
| `farmcore/route.go`: `DecideRoute`, `PickMachine`, `MoveMargin` moved from `gateslot`; tests | G1 placement over connected peers, G2 tie order, G3 next peer first, G8 no local fallback, G11 exports |
| `gateslot/chooser.go`: `Placement.Farms`, `LocalBarred`, `WaitingPeer`, `Choice.Peer`, `ChoiceRecord.Peer`; tests | G1, G2, G8, G11 |
| `gatecli/farmchoice.go`: `peerFarms`, `awaitPeers`, `decideRoute`, failed set, `failPlacement`, `moveLine`; tests | G1, G3, G8 |
| `*farmRefusal` in `farmroute.go` | G8 refusal past `RedialGrace` |
| `farmPinned`: `farm` runs fail with no local fallback | G8, through D7's "A `farm` run fails the same way" |
| `keptOffEntry`, `execution.keptOff` in `run.go` | G8 |
| `Pairing.Row`, `newFarmPairing`, `hubFarmPairing`, `farmlink.go` | G6 pairing names the row, G11 |
| `farmcore.Admit` rows, `farmserve/peers.go`, `beginProvision`; tests | G7 server refusals |
| `peerengine` `KeptOff`, `SetKeptOff`, policy field; tests | G4 record and policy |
| `peercli` `keep-off` and `--remove`, `refuseGrant`; tests | G4, G5 refused like `approve` |
| `shellguard` row; tests | G5 |
| `peercli/list.go`: `kept_off`, `keep_off_does_not_move`, `linkedHub.Scoper`, `localBeams` | G10 list |
| `farmkit` `setKeptOff` | Forced by the G7 tests |
| Package docs | Forced |

No change is unrequested.

**Decisions, and what builds them**

| Decision | Built by |
|---|---|
| G1 | Built, except finding 3 |
| G2, G3, G4, G5, G7, G11 | Built |
| G6 | Partly built (finding 5) |
| G8 | Partly built (findings 1 and 2) |
| G9: `RunBar` tiers, `beam.gate_host: local` and a switched-off hub run here | Built. `RunBar` is unchanged and runs ahead of `placeTier`. |
| G10 | Partly built (finding 4) |
| Both added entries on OSL46 (arbiter, parent) | No change, and none is asked for |

**Findings**

1. **BLOCKING, `scope`, `internal/gatecli/farmroute.go:281-303`.** A kept-off row still runs on this machine after a peer has granted the lease.
   - The goal asks for "no local fallback for a kept-off row". The diff applies it only up to the grant.
   - When `runFarm` returns a `fallback`, `placeRun` returns `done=false` and the tier runs here.
   - No verdict, a shortage or a runner crash goes to `rerunAfterFarm`, which takes local slots (`:442-466`, `:756-792`).
   - Budget re-runs (`:479-499`) and skipped tests (`:450-452`, `:679-724`) also run here.
   - None of these paths reads `e.keptOff`, and the change description does not mention them.

2. **MEDIUM, `scope`, `internal/gatecli/farmchoice.go:135-138`.** A kept-off run whose dependencies cannot be read or exceed the frame cap runs here.
   - `farmBar` does the same for an unreadable toolchain or an unsendable dependency (`farmroute.go:200-206`).
   - D7 exempts only `RunBar` tiers, `beam.gate_host: local`, and a hub with the farm off or no peers. These causes are outside `RunBar`.
   - The change description's "Design decisions" section states the exemption as the writer's own choice. No added entry or ruling licenses it.

3. **MEDIUM, `scope`, `internal/farmcore/route.go:184-198` and `internal/gatecli/farmchoice.go:322-349`.** A run with this machine as a candidate still waits for a down peer.
   - With no peer up and one expected, `DecideRoute` returns `RouteWait`, and the run waits up to `farmExpectBound`.
   - D7 says: "Outside keep-off, placement weighs connected peers alone, so a peer that is down costs no dial wait".
   - `route_test.go` pins the contrary case as `ARunWithThisMachineAsCandidateWaitsForAnExpectedPeer`. The change description says the wait was kept.

4. **MEDIUM, `scope`, `internal/peercli/list.go:94-123`.** `lym peer list` does not name exactly the hubs and beams that keep-off leaves here.
   - **Hubs missed:** it omits a hub whose `gate.farm.peers` names only unapproved or unreachable peers, one with an empty `gate.farm.listen`, and one whose row names no farm language. `RunBar` keeps each of them here (`placement.go:103-110`).
   - **Hub named wrongly:** a hub with empty `gate.farm.peers` and a `gate.farm.ssh` matching one approved farm-user peer is listed as staying. `ChoosePeer` gives it a live peer, so keep-off does move it (`farmcore/peers.go:146-153`).
   - **Root missed:** `localBeamsOf` lists `DobbyStart(prime).Beams()`, which skips the prime (`internal/hubgeom/dobbygeom.go`, `localBeams`, `entry.Main`). A root whose own `beam.gate_host` is local is never named.

5. **MEDIUM, `scope`, `internal/gatecli/farmssh.go:521-564`.** Only the chosen peer is ever handed a pairing that names the row.
   - `startFarmOverSSH` sends the handoff to the peer `choosePeerFarm` picks, while placement now weighs every live peer.
   - A further farm-user peer keeps its stored pairing, which has no row if an earlier build wrote it.
   - Once that peer keeps any row off, it refuses all of this hub's runs as row-unnamed, even when the hub's own row is not kept off.
   - The way forward it prints, `lym gate farm pair` (`internal/farmserve/peers.go:74-79`), reaches the chosen peer alone.
   - An own-user peer is not affected, since `RelayFarmLink` writes the row at each link.

**Tool calls**

- One: `internal/hubgeom/dobbygeom.go` (`localBeams`, `beamPair`) and a search for `Beams` in `internal/dobbyengine`. My context held only the opening of `DobbyStart`, not what its `Beams` seam returns.

I created no throwaway repository.
