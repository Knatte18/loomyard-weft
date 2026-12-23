```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's bounds, guards and claims about existing code (bound-breaker lens).

**Findings**

1. **BLOCKING, D13: the start probe runs outside the unit, so swap still shuts the machine out.**
   - `UnitStarts.OwnUserServer` in `lymnet/farmserve/unitstarts.go` says: "A start through the unit runs the start probe first, whose refusal the unit's start would not show." That probe runs from the calling command.
   - Counterexample: on a laptop with a swap file, `lym peer join` runs the probe in the terminal's cgroup, where `memory.swap.max` is not 0. The probe refuses, and the unit that holds the limit is never started. The way forward names the same command, so it loops.
   - Fix: the pre-start probe must judge swap by the unit's own limit, or run under it. An acceptance row should cover the start path, not only the probe table.

2. **BLOCKING, D10 and Open risks: a machine that joined by itself can become a trusted orch.**
   - `--trust-orch <machine>` takes a name, and D3 takes the name from the peer's own word at first contact.
   - Counterexample: the operator joins with `--trust-orch septim` before the real Septim is learned, or after a `--remove` forgot it. A rogue node of the same user announces the name `septim` first and is learned under it. Its orch mail is stamped `trusted orch`. The real Septim is then refused as a name clash.
   - This breaks "must not let a machine that joined by itself instruct this machine's agents" and the risk text "It cannot … instruct an agent".
   - Fix: take trust only for a peer already learned and shown with its node in that join, and bind it to its key.

3. **MEDIUM, D1 and D2: `--farm-for <machine>,…` has the same hole.** Whoever first claims a listed name is served, so the allowlist bounds names and not machines. Bind an entry to the learned key, or state the bound.

4. **MEDIUM, D7 and D15: a farm-user farm can be left with no way to start its server after the upgrade.**
   - The new release installs in the operator's `lym`. The farm user's `lym` changes only when its running server takes the share or a login deploys it.
   - Counterexample: the server is down when the release arrives, as after a reboot, since today a sender starts it. The new peer service logs in with its new loopback key. sshd asks the farm user's old `lym farm keys`, which knows approved peers and no such self entry. The login fails, senders no longer log in, and nothing updates the old `lym`.
   - D15 promises that an upgrade never cuts a farm off for good. The record should say how the key is written so the old `lym` admits it, or name the setup script rerun.

5. **MEDIUM, D15: "with the reach it had" does not hold.**
   - On the farm side, today's acceptance is per hub origin. The derived role farms for the peer, so hubs the operator declined are now served.
   - On the sender side, `gate.farm.peers` limits which farms get a hub's code. With the key dropped, code goes to every approved peer that accepts this machine, also one the hub never listed.
   - Fix: keep both limits until the operator's join, or state the widening.

6. **MEDIUM, D12 and D15: dropping the config keys cuts off machines still on the old build.**
   - The hub's base file lives in the shared Bolt checkout. Counterexample: Neve upgrades and its walk drops `gate.farm.peers` and commits. A second sender of the same hub, still on the old build, pulls it, reads an empty list and stops sending.
   - D15 covers skew on the link only, not in shared config.

7. **MEDIUM, D3 and D15: "every connection opens with the key proof" cannot hold towards an old build.**
   - Today's exchange expects hello, then offer, then link frame, and an open link ends on any unknown frame type (`takeFrame`). A separate proof frame sent first would end the connection, so the release would never travel.
   - The record should say that the proof travels as added fields in today's frames, or that the build is told apart before it.

8. **LOW, Open risks: the list of what a rogue machine gains is incomplete.** As a sender it names OS packages, which enter the farm's root setup script. The operator then installs them as root on the next run of that script.

9. **LOW, D5: the strand refusal does not bind the far side.** `refuseGrant` reads the process environment, which an SSH login does not carry. An agent that can use the operator's SSH key can run the far-side step directly. The record states no bound for this.

10. **LOW, D8: a block is evaded by adding the machine to the tailnet again.** A new node id, key and name match nothing blocked. The record names tailnet removal as the full remedy but does not state this limit.

**Claims attacked**

- D1, nothing found or served before a join: held.
- D1, a join admits only D3 and D5 peers: held.
- D2, each side enforces its half: held, bar finding 3.
- D3, a key is learned only from a listed address: held.
- D3, a known name from another node is refused: held after first contact only (finding 2).
- D4, a proxied connection is served only with a known key: held.
- D4, two WSL machines learn each other: held, since each dials.
- D5, the key line runs one command: held. Far-side guard: broken (finding 9).
- D6, no `farmwire` outside Tailscale or SSH: held.
- D7, a farm starts its own server: broken in the upgrade case (finding 4).
- D8, the block survives a rename on the same node: held. Survives a re-added node: broken (finding 10).
- D9, the pool bounds the farm: held.
- D10, a link alone gives no orch trust: broken by a claimed name (finding 2).
- D11, no key pinned in the background: held.
- D12, nothing leaves without `--send`: held.
- D13, a limit of 0 on the server's cgroup or an ancestor keeps its pages out of swap: held. Swap no longer refuses the machine: broken (finding 1).
- D15, an old peer still takes a release: held only under the condition in finding 7. Reach unchanged: broken (finding 5).
- Constraint, `noswap` refused in a user namespace: held, as observed in the writer's run.

**Tool calls**

- `lymnet/peerservice/release.go` and the rest of `link.go`: my context held only the first part of the link code, not how a release push or an unknown frame is handled.
- `internal/peercli/verbs.go` `refuseGrant` and `lymnet/farmserve/unitstarts.go`: my context lacked how the strand guard reads and in what order the own-user start probes.
- Greps of the shared-release, restart and machine-name code: my context lacked where a farm server's pin is read and how the peer service restarts.
