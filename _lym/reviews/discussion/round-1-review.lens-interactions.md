```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens over the record's decisions D1–D16, round 1.

**Pairs checked**
- D1×D3, flags bound to a key vs automatic key replacement: broken (F6)
- D1×D7, `--farm-for none` and leave vs keeping the server running: held
- D1×D8, bindings, leave and blocks: held, bar the emptied list (F12)
- D1/D2×D4, any role on a new WSL machine vs the Windows script: broken (F8)
- D1×D9, `--slots` and pool: held
- D1×D10×D15, `--trust-orch` list vs inherited trust: undefined (F12)
- D1×D11, first round and one yes: held
- D1/D8×D15, forget, block and leave vs the derived role: broken (F4)
- D2×D7, role check vs "entry with no hub gets no lease": held only if link hubs fill entries (F3)
- D2/D8×D4, named refusal vs "nothing more": broken (F7)
- D2×D13×D15, a sender's old enabled server unit: held, the role decides every start
- D3×D5, key change and rename on an SSH link: broken (F6)
- D3×D6, crossing dials: held
- D3×D8, block by node id: held
- D4×D6, dialling into WSL: held
- D4×D11, first round vs a WSL answerer: broken (F5)
- D4×D15, stale feed on an upgraded farm: held
- D5×D7, loopback-only key vs port proxy: held
- D5×D8, block vs key line: held, the far service refuses
- D5×D11, pin on the far machine: held
- D6×D7, standing farm connection vs restart on its end: broken (F1)
- D6×D8, block during a run: held
- D7×D7/D15, swap back vs the release share: broken (F2)
- D7×D8, bound on serving the release vs a granted run: broken (F9)
- D7×D15, policy entries vs an old farm user's `lym`: broken (F3)
- D7×D9, own hub-less entry in the pool: held under the new pool
- D9×D13, pool, RAM root and swap: held
- D9/D12×D15, first join on an old record: undefined (F10)
- D10×D15, inherited mail trust: held
- D12×D14, retired keys and verbs: held
- D14×D15, `peer start` on an old record: held
- Criteria and constraints: D8's live check breaks on D4 (F7); D7's restart test names a run, while the Decision names a connection (F1); the rest held

**Findings**

**F1. MEDIUM, design. D6, D7 and D7's acceptance bullet.**
- D7 restarts the peer service "once the farm connections it relays have ended". D6 defines a farm connection as one per hub.
- That connection is standing. The listener holds the farm between runs, and it only drains on a drain cause, never for want of runs.
- So a peer service that installed a release may never restart, while it takes no new connection. Its machine stays on the old build and the skew blocks gates.
- The criterion tests "after a relayed run ended", which is a different condition.
- Fix: wait for relayed runs or leases to end, then close the standing connections.
- Evidence: `lymnet/farmlisten/drain.go:73-110`; `lymnet/farmserve/dial.go:61-65`.

**F2. MEDIUM, design. D7, swap back.**
- The swap back puts the older release in through `release-install`. The peer service still holds the new release and shares it.
- The restarted server reads the share at its start and takes any verified newer release that its update record does not refuse.
- A release that the login installed and that then failed the check is not in that record. The server therefore takes it again, and the swap back undoes itself.
- Today the caller's failed-release record stops only the caller's own deploys.
- Fix: say who records the failed serial, and that the share stops offering it.
- Evidence: `lymnet/farmserve/push.go:125-139`; `lymnet/farmserve/sharedrelease.go:22-29,145-176`; `lymnet/farmlisten/deploy.go:618-629`.

**F3. MEDIUM, design. D7 with D2 and D15.**
- D7 says no other machine's key reaches the farm user, and that today's `lym farm keys` admits the machine's own entry.
- Today's `KeyLines` renders every policy peer, and returns an error for the whole list when one peer has no public key.
- If the new policy leaves out peer keys, an old farm user's `lym` answers no key at all, so the fallback login fails. If it keeps them, foreign logins stay open until that `lym` is replaced.
- "An entry with no hub is given no lease" also needs every sender's entry to carry the link's hubs, which no Decision says now that per-hub acceptance is gone.
- Fix: state what the policy holds for other peers until the farm user's `lym` is new, and where an entry's hubs come from.
- Evidence: `lymnet/peerengine/policy.go:122-151`.

**F4. MEDIUM, design. D15 with D8 and D1.**
- D15 derives "joined" from "approved peers and no role". `lym peer forget` or `block` of the only peer empties that list.
- The machine then reads as not joined, and D1 says its peer service does not run. The operator only removed one peer.
- The derived sender half also flips when a hub's `gate.farm.enabled` changes.
- Fix: write the role into the record once, at the first read by the new build.
- Evidence: `lymnet/peerengine/record.go:517-542` (removal leaves no other mark).

**F5. MEDIUM, design. D4 with D11.**
- D11's first round asks peers for name, node and release key. D4 has a WSL distribution tell an unproven caller its name and key "and nothing more".
- A machine whose only answering peers are WSL distributions sees no release key and pins none. It then takes no release until a later join, which meets the same answer.
- Fix: let D4's answer include the release key, which is public.
- Evidence: record D4 and D11; `lymnet/peerservice/discovery.go:319-326`.

**F6. MEDIUM, design. D3 with D1 and D5.**
- D1 binds `--farm-for` and `--trust-orch` to a machine's key. D3 then takes a new key from the same node id without asking. Only the rename case says the bindings follow, so whether a new key inherits orch trust is undefined.
- D5 refuses a changed key until the operator joins again. A peer linked both ways falls under both rules.
- After D3 takes the new key, the SSH stand-in's `authorized_keys` line still holds the old one.
- That line also runs `lym peer link <machine>` with the old name after a rename.
- Fix: state one rule for a peer with both links, and what happens to the bindings and the key line.
- Evidence: `lymnet/peerengine/linkline.go:92-108`.

**F7. MEDIUM, design. D8 and D2 with D4, and the live-trial bullet for D8.**
- The trial requires a blocked machine's next call to name the block. D8 ends the link and drops the entry.
- On a WSL farm the blocked key is then one the distribution does not hold, so D4 tells it only name and key.
- The sender cannot tell a block from a farm that is down. Septim is such a farm.
- Fix: a machine that proves a blocked key is told of the block, or the criterion changes.
- Evidence: record D4, D8 and live trial; `docs/research/peer-machines-live-trial.md`, step 4 (the same gap after a revoke).

**F8. MEDIUM, design. D4 with D1 and D2.**
- On a new WSL machine the join writes the Windows script and stops, whatever the role. That includes `--send` alone.
- That script readies a farm. It creates the farm user and RAM root, turns interop and drive mounts off, sets swap to 0 and turns hibernation off.
- D2 says a send-only machine runs no farm server, yet the only listed way out is `--own-user`.
- Fix: give a send-only WSL machine the feed without the farm steps, or state the cost.
- Evidence: `lymnet/peerengine/windowssetup.go:96-116,134-136`.

**F9. MEDIUM, design. D7 with D8.**
- When no server serves the release "within a bound", the peer service uses `release-install`, which ends a running server.
- A farm user's server takes a shared release only once its active runs end. A run longer than the bound makes a healthy, draining server look failed, and its runs are killed.
- D8 promises that granted runs finish.
- Fix: count the bound from when no server runs, or from the end of the active runs.
- Evidence: `lymnet/peerengine/setup.go:244-262`; `lymnet/farmserve/sharedrelease.go:104-110`.

**F10. MEDIUM, design. D15 with D1, D2 and D9.**
- After the upgrade the operator may run `lym peer join` with no role flags, and the machine starts to learn new peers.
- The record does not say what the inherited limits become: "those hubs alone", the summed pool, and "any approved peer". D1's role has no per-hub form, and D1 says a later join changes only what its flags name.
- Two readings follow: a hidden hub limit no flag names, or a silent widening to all of a peer's hubs.
- Fix: state the role and pool after that join, and show them before the yes.
- Evidence: record D1, D9 and D15; `lymnet/farmcore/peers.go:193-207`.

**F12. LOW, consistency. D1 with D8 and D15.**
- It is not said whether a later `--farm-for <machine>` or `--trust-orch <machine>` replaces the list or adds to it. Replacing would drop trust D15 kept.
- Forgetting the only machine `--farm-for` names leaves a farm half that serves no one, with its server running.
- Fix: one sentence for each.

(There is no F11.)

**Tool calls**
1. `lymnet/farmlisten/drain.go` and a search for idle handling: whether a farm connection ends between runs, which my context did not show.
2. `lymnet/farmserve/push.go`, `updaterules.go` and the refusal writers: whether a swapped-back release would be refused from the share, which my context only named.

No throwaway repository was created.
