```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already write or read the state D1 to D9 change.

**Findings**

1. **BLOCKING, D3 and D4: pairing a hub with one farm machine removes it from every other machine.**
   - Evidence: `internal/gatecli/farmmachine.go:109` says pairing "also drops the hub's packages from every other farm machine's record and rewrites that machine's script".
   - Under D3 a hub lists several peers. Pairing it with Neve would strip it from Septim's script, which carries the keys and the D4 acceptance facts. Septim's approval of that hub is then undone.
   - The record never says that pairing with one peer leaves the others alone.

2. **BLOCKING, D3 and D7: the record never says how `gate.farm.enabled` relates to `gate.farm.peers`.**
   - Evidence: `internal/farmcore/placement.go` (`FarmEnabled`, line 98) and `internal/farmcore/listener.go` (`ListenRefusal`: `ListenFarmOff`, `ListenUnpaired`, `ListenForwardUnset`) still gate placement and the listener on `gate.farm.enabled`, a listen address and a single SSH destination.
   - A hub with peers listed but `enabled` off never starts a listener.
   - A hub with several peers has no single destination that `ForwardUnset` can be judged against.
   - D3 calls an empty `peers` list "off" but leaves `enabled` in place as a second switch with no stated meaning.
   - The listener's start and refusal rules assume one SSH destination per hub. D7 says only "one connection per live peer".

3. **MEDIUM, D3: the reinterpretation cannot learn the farm's machine name offline.**
   - Evidence: the farm-machine record is keyed by `<host>-<port>` and holds no machine name (the `farm-pair-finds-machine-dest` entry).
   - The farm names itself only in its live Hello: `internal/farmwire/messages.go:82` (`Machine`).
   - `hubreconcile` runs over records with no connection, so "writes that farm's machine name into `gate.farm.peers`" has no source. The record should say where the name comes from: a Hello mirrored into the record, or the operator.

4. **MEDIUM, D5 and D6: nothing starts the server for a farm-user machine that takes no inbound connection.**
   - Today a gate call starts the farm user's server over the sender's SSH login (`farmcore` decides when a gate call may start it).
   - D5's runner-dials mode has no such login. D6 has `lym machine start` start only the own-user server.
   - An inbound-less machine with a farm user, such as a WSL farm behind NAT, therefore has no path that starts its server.

5. **MEDIUM, D6: in own-user mode, the existing gate-call start path would push a server binary.**
   - Evidence: `internal/gatecli/pair.go` keeps and prunes farm server binaries and writes the start script. The gate call's server start runs that path.
   - D6 says the forced command "starts the server and nothing else, so the start script of today does not run there", but never says the sender's start path stops pushing a binary to an own-user peer.
   - Today that push is refused only by the forced command. The sender then sees a failed start, not a cause naming own-user mode.

6. **LOW, D4 bound: `lym gate farm throttle` is a per-sender setting.**
   - Evidence: `docs/gate-farm.md:452-470` says it limits "this machine's runs" to one slot on a named farm machine, keyed by `<host>-<port>`.
   - It does not lower the serving machine for every peer, so the bound misstates it.
   - Its key is a host-port, not a peer name, so it also cannot name a runner-dials peer, which has no SSH destination.

7. **LOW, D1 and D8: the hub view's farm panel cannot show a runner-dials peer.**
   - Evidence: `internal/hubview/farm.go` lists farm machines from the farm-machine records. D1's peer record is separate.
   - A runner-dials peer has no farm-machine record, so the panel omits it. The record says nothing about this.

**Paths traced**

| Decision | Path | Result |
|---|---|---|
| D1 | the `lym peer revoke` path against farm-side pairing files (`internal/farmserve/pairings.go`) | survives only if revoke also reaches the farm user's pairings; covered via the D4 script |
| D3 | `farmmachine.go` re-pair drop | breaks (1) |
| D3 | `placement.go` and `listener.go` reading `gate.farm.enabled` and the single SSH destination | breaks (2) |
| D3 | `hubreconcile` naming a farm from its record | breaks (3) |
| D4 | throttle record | misread (6) |
| D5 | gate-call server start for a farm user with no inbound connection | breaks (4) |
| D6 | the gate call's binary push and start script against the forced command | silent (5) |
| D7 | `auto` chooser in `internal/gateslot/chooser.go` and fallback in `internal/gatecli/farmattempt.go` | survive once rewritten as stated |
| D8 | hub view `gate-runs` reading the listener mirror | survives, with new rows |
| D8 | `internal/hubview/farm.go` | silent (7) |
| D9 | the listener's release offer and install over `farmwire` | survives over the relay, which carries `farmwire` unchanged |

**Tool calls**

- Grep of `pair.go`, `pairings.go` and `farmcore` for the re-pair drop and readers of `gate.farm.enabled` and `gate.farm.ssh`: my context lacked who reads the switches.
- Read of `farmcore/listener.go` lines 130 to 200 and grep of `farmmachine.go` and the docs: my context lacked the listener refusal facts and where the re-pair drop happens.
- Grep of `farmwire` for a machine name and of the docs for throttle: my context lacked the Hello fields and how throttle is scoped.
