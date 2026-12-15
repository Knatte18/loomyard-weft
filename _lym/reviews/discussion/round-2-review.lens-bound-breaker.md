```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked each bound, guard and claim about existing code in the decision record.

**Claims attacked**
1. D1 Bound: "A revoked peer whose key the farm user's `authorized_keys` still holds reaches only its forced command": **broken** (F-BB1).
2. D5 Bound: "in both modes a peer's login runs only its forced command … a farm-user login gets back only the remote forward its transport uses": **broken** (F-BB1).
3. D5 Rationale: "A forced command per peer key gives a farm user's server a peer identity no peer can forge": held for the lease path, since the forced command tags the pairing with `<peer>`. It is broken for the forward path, which carries no identity (F-BB1).
4. D6: "so no root step runs" in own-user mode: **broken**, because the install dir and toolchain parent are root-made paths (F-BB2).
5. D6: tmpfs over `/srv` in the server's own user and mount namespace needs no write right on `/srv`: held (`user_namespaces(7)`). It also hides the real `/srv` from runners.
6. D6 Bound: "no other file of the operator's" stays readable outside home: held under a subordinate id with no supplementary group. A drvfs `/mnt/c`, whose files show the operator's uid with world bits, would break it, but the kept `probeWindowsDrives` refuses such a mount (`internal/farmserve/probe.go:191`).
7. D6: an own-user Hello says it takes releases, so no bare binary is sent; an Update frame that reaches it anyway is refused with a down cause: held. An old-build listener that ignores the Hello field meets that refusal.
8. D4 Bound: a peer's runs never exceed its cap: held, because the server rereads the policy at every lease.
9. D4: the farm user may read the policy file and directory and write neither: held as stated.
10. D3 Bound: a machine outside the hub's peers never receives the hub's code: held on the sender side.
    One gap: a legacy stored pairing on Septim has no peer and no origin (`internal/farmwire/pairing.go:65`), and a `-swapped` restart serves stored pairings. The record does not say what the new server does with such a pairing or with a missing policy file. The sender's record check still keeps code off, so no bound breaks.
11. D2 Bound: `approve` refuses a token trusting another release key, and `offer`/`approve` refuse with no trusted key: held.
12. D5: `lym peer link` refuses in a tent and outside sshd; a local operator-user caller gets only what the operator's files hold: held.
13. D5: the relay reaches only a listener of a hub that is on and names the peer, for an approved peer: held.
14. D7: a kept-off run fails only when no listed peer is connected or expected within `FirstDialGrace`/`RedialGrace`: held. Those checks are listener-wide (`len(s.Farms) == 0`, `internal/farmlisten/state.go:171-184`), and that suffices, because the run waits whenever any peer is connected.
15. D1 Bound: on an untented machine an agent that clears `LYM_STRAND_NAME` and passes the shell guard can still grant: held, since the record states this gap itself.
16. D6 / `PATTERN-gate-farm` "RAM": held. The kept swap probe refuses a machine with swap.

**Findings**

**F-BB1 — BLOCKING, design, `_lym/discussion/decision-record.md:105` (D5), also line 48 (D1 Bound) and lines 128–129 (D5 Bound)**
- **Summary:** `restrict,port-forwarding` with a forced command does not confine a login to that command. A client that runs `ssh -N -R <port>:…` opens no session channel, so `lym farm entry <peer>` never runs, and sshd still grants the remote forward. No `permitlisten` bounds the port.
- **Counterexample:** a revoked peer, before the peer setup script reruns, or any approved peer can bind any free port on the farm machine's loopback. It can take the port another sender's reverse forward uses (`gate.farm.transport: ssh`), so that sender's server dials the attacker's endpoint: a denial of service, and the attacker sees that server's proof exchange.
- **Why the record's claims fail:** the claims that a revoked peer "reaches only its forced command, which refuses it" and that a login "gets back only the remote forward its transport uses" are false. The forward also carries no peer identity.
- **Fix:** add `permitlisten="localhost:<port>"` per peer key, a port fixed per peer in the D1 record. Alternatively, grant no forwarding to keys whose sender does not use the ssh transport. Then restate the D1 and D5 Bounds on what a revoked peer can still do until the script reruns.
- **Evidence:** `man 8 sshd`, `command=` entry (OpenSSH_10.2p1): "Note that the client may specify TCP and/or X11 forwarding unless they are explicitly prohibited" and "this option applies to shell, command or subsystem execution"; `permitlisten` entry: "Limit remote port forwarding with the ssh(1) -R option…".

**F-BB2 — BLOCKING, design, `_lym/discussion/decision-record.md:145` (D6)**
- **Summary:** D6 claims "no root step runs" in own-user mode, but it names only the RAM root. The server also needs its install dir, which holds the pairings, peers' directories and the D8 status record, and a toolchain parent.
- **Where those live today:** both are fixed root-made paths, `lymdirs.FarmInstallDir` = `/var/lib/lymfarm` and `lymdirs.FarmToolchainParent` = `/var/lib/lymfarm-toolchains`. The setup script creates them as root (`install -d -o {user}`), and the server defaults to them (`internal/farmserve/serve.go:175`, `internal/farmserve/launch.go:92`).
- **Counterexample:** on OSL46 the operator cannot create `/var/lib/lymfarm`. Placed under home instead, the runner's home tmpfs mask hides the toolchain, and a subordinate id cannot read operator-owned 0700 dirs. So own-user runs have no readable toolchain and no install dir, or need a root step.
- **Fix:** name in D6, through `lymdirs`, the own-user install dir and toolchain parent: for example, both inside the server's `/srv` tmpfs, or another path the operator's user can create outside every runner mask and readable by the subordinate ids. State where D8's status record lives in own-user mode.
- **Evidence:** `internal/lymdirs/dirs.go:503,507`; `internal/gatecli/farmssh.go` step 4 of `farmSetupScript`.

**Tool calls:** none. No throwaway repository was created.
