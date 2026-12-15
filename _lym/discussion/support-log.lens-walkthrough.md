```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism step by step on one concrete case and checked whether the end state meets the decision's purpose.

**Findings**

1. **BLOCKING — D3 with D1/D4: the existing Septim farm does not carry over.**
   - Case: the LoomYard hub on Neve, with `gate.farm.enabled` on and paired with Septim.
   - Step 1: the reinterpretation writes "that farm's machine name" into `gate.farm.peers`. Its input is the farm-machine record. That record is keyed by host and port and holds no name (see `farm-pair-finds-machine-dest`'s body). `farmwire` and `farmserve` carry no machine name either (my grep found none outside tests). So step 1 has no name to write.
   - Step 2: the pairing becomes a peer approved "on this machine". D1 makes a link live only once both records name each other, and D4 makes Septim's server take a lease only for a peer its acceptance facts name. Septim's acceptance facts reach the server through a new setup-script step that has not run.
   - End state: Septim refuses the hub's runs. That contradicts D3's "keeps it … with no re-pairing".
   - The record needs two more pieces: a source for the farm's name, such as the farm's Hello reporting it, and a rule that an existing farm-side pairing counts as acceptance until the operator restates it.

2. **BLOCKING — D1 revoke and D4 `serve off` on a farm-user machine.**
   - Case: Neve's operator revokes OSL46, or runs `serve off`. Neve serves as the `lymfarm` user.
   - The verb runs as the operator and writes the D1 record. D4 says the farm-user server reads its acceptance facts from the setup script's output, and D1 says the peer's key sits in `lymfarm`'s `authorized_keys`, which a root script wrote.
   - Neither write reaches that server or that key. The revoked peer still logs in and still gets leases, so D1's "server takes a run only from a peer its own record approves" fails on every farm-user machine.
   - The record needs a channel from the operator's verbs to the farm user's server, or it must state that revoke and `serve off` there need the setup script rerun, and bound the gap.

3. **MEDIUM — D1/D2: the key is created after the offer that needs it.**
   - Case: Neve runs `lym peer offer osl46` first.
   - D2's token carries "its per-peer public key". D1 creates that key "on first approval". With no approval yet, the offer has no key to print.
   - If Neve approves first, D1's record wants "the peer's public key from its offer", which has not arrived.
   - The record should say which verb creates the per-peer key, `offer` or a shared helper, and that `approve` without `--offer` records the peer half-approved.

4. **MEDIUM — D2: the pin comparison fails on the signing machine.**
   - Case: Neve, which holds the release key and no pin, approves OSL46's token. That token carries OSL46's pin of Neve's key.
   - D2 refuses a token "whose release pin key differs from this machine's pin". Neve has no pin. `lymrelease` says a machine with a key and no pin trusts its own key.
   - As written, the comparison refuses or is undefined on exactly the deploying machine. It should compare the trusted key, meaning the pin, or the machine's own key when it holds no pin.

5. **MEDIUM — D2: the machine mail has no address.**
   - Machine mail is addressed `<machine>::<hub>:<role>`, and D2 sends to "that machine's prime orch". The sender has no record of the other machine's hubs.
   - The record should name the address, or a machine-level recipient such as the peer's Slack relay.

6. **MEDIUM — D7: a kept-off row meets a tier that cannot leave the machine.**
   - Case: OSL46 keeps Go off. The LoomYard hub has a tier that `RunBar` bars from the farm (a results file, multiple invocations, or `gate.tiers.<t>.farm: false`).
   - D7 gives no local fallback, so that tier fails on every gate call. Its way forward, removing keep-off, also brings every other Go tier back to OSL46.
   - The record should state the precedence: a tier the farm bar keeps local still runs here, or the gate refuses it once with that cause.

7. **MEDIUM — D6: own-user mode has no RAM root.**
   - Case: OSL46 serves in own-user mode.
   - `internal/farmserve/ramroot.go` keeps a tmpfs already mounted at the RAM root. Without one it mounts its own, "which needs the capability to mount". Today the root setup script provides the farm user's tmpfs.
   - In own-user mode no root step runs and the operator's user cannot mount, so the server starts with no RAM root and grants nothing. D6's grant of "the run's RAM-root tree" has no tree behind it.
   - D6 needs to say where an own-user server's RAM root comes from, or what it uses in its place. It also rests on unprivileged user namespaces being available on OSL46, which is unchecked and belongs with the tenter risk.

8. **LOW — D4/D6: no rule chooses the serving mode.**
   - Case: Neve approves OSL46 only so that Neve can send. D4 says Neve "serves once it approves its first peer".
   - D6 picks own-user mode "where none [farm user] can be added", but no fact or setting decides that. So Neve may start serving under the operator's user, tented, without the operator choosing to.
   - The mode should come from a stated input, such as an approve flag or a found farm user.

9. **LOW — D5: the relay's target and the token's timing are unstated.**
   - The relay targets "the listener of one hub", but the forced command names only the peer. The hub has to come from the client's requested command, and the record should say so and bound it.
   - The `farmwire` handshake needs the hub's token first. D5 says the pairing data travels "over the same relay" without stating that it is sent before the handshake.

10. **LOW — D8: the rows' page is unstated.**
    - The `gate-runs` panel lists the page hub's runs. Runs that peers send belong to no hub on this machine, so D8 does not say which page or panel scope shows them.

**Decisions checked**

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | Neve and OSL46 approve each other, then Neve revokes | Not met (findings 2, 3) |
| D2 | Neve offers to OSL46 over Slack | Not met (findings 4, 5) |
| D3 | LoomYard on Neve, paired with Septim | Not met (finding 1) |
| D4 | OSL46 accepts LoomYard at 1 slot; Neve runs `serve off` as farm user | Met in own-user mode, not met in farm-user mode (finding 2) |
| D5 | OSL46 with no inbound connection serves Neve | Met, with gaps (finding 9) |
| D6 | OSL46 in own-user mode | Not met as stated (finding 7) |
| D7 | OSL46 keeps Go off, peers `[septim, neve, osl46]` | Met for tiers that can go to the farm; fails for tiers that cannot (finding 6) |
| D8 | Septim's watch window, and the hub view on Neve | Window met; hub view rows' page unclear (finding 10) |
| D9 | Neve deploys, and OSL46 receives through a peer link | Met; how an own-user server restarts after a release swap is not stated |
| D10 | Doc and glossary lines | Met |

**Tool calls**

- Grepped `internal/farmwire` and `internal/farmserve` for a machine or host name in the farm's messages. My context did not show whether a farm reports a name, which D3's carry-over needs.
- Grepped `internal/farmserve` for files that set up the RAM root. My context did not show how the RAM root is obtained, which D6's own-user mode needs.
- Read `internal/farmserve/ramroot.go`'s comments and mount lines. This confirmed that a missing tmpfs is mounted only with the mount capability.
