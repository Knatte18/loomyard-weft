```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens over the record's own decisions. This rests on the inherited context alone.

**Findings**

1. **BLOCKING, D15 × D6/D7: a pair joined today over SSH alone is cut off for good.**
   - D15 carries the release over "a link … in today's frames". That peer-service link exists only on a tailnet; without Tailscale there is none today.
   - Such a pair (`gate.farm.transport: ssh`, farm-user farm) works through the sender's login to `lymfarm`. D7 removes that login, and D12 retires the key.
   - D5's operator login, key line and confirmed host key do not exist for it.
   - D15 says "peers paired today keep working" and that an upgrade must not "cut a farm off for good". Neither holds here.
   - Fix: say what an SSH-only pair does, such as naming `lym peer join --ssh` as the required step, and narrow the title and rationale.

2. **MEDIUM, D3 × D10 (also D1 `--farm-for <machine>`): trust by name goes to whoever claims the name first.**
   - `--trust-orch osl46` or `--farm-for osl46` may name a machine not yet learned, or one forgotten after `lym peer leave` or a block's `--remove`.
   - D3 learns the self-declared name from any untagged node of the user. A newcomer that calls itself `osl46` first then gets trusted orch mail or farm service.
   - This breaks the Open risks claim that a newcomer cannot "instruct an agent (D10)".
   - Fix: let both flags name only a peer already learned or shown in that join, and bind the trust to its key and node id. Drop the trust when the peer is forgotten.

3. **MEDIUM, D7 × D15: a farm-user server that is stopped at upgrade may never start.**
   - Today the sender starts it over SSH. After the upgrade only the machine's own loopback key can.
   - The key lines come from the farm user's own `lym` (`lym farm keys`). That stays the old build until the farm server takes the shared release, and a stopped server takes nothing.
   - Fix: require the loopback key's policy entry to be readable by today's build, or name the peer setup script as the step.

4. **MEDIUM, D1 × D11: the join's discovery round comes before the yes it is part of.**
   - D11 shows the machines found and the key they name, and "the same yes pins it".
   - D1 says nothing is found or sent until a machine joins.
   - A round before the yes already hands name, key and role to the others. They learn and link the machine even if the operator then answers no.
   - Fix: make the pre-yes round trade no recordable key, or take the opt-in yes first and ask separately for the key.

5. **MEDIUM, D3 × D8: `lym peer block <machine> --remove` is given two meanings.**
   - D8 has it lift a block. D3 uses it to forget a known peer that was never blocked, whose name another node now claims.
   - Followed literally on an unblocked peer, it does nothing. Blocking first and then removing leaves the old key's fate unsaid.
   - Fix: state that a block drops the entry and its removal leaves none, or give a separate forget step.

6. **LOW, D1/D2 × D7: nothing can stop a farm-user server.**
   - `leave` "stops … the farm server", and a send-only machine "runs no farm server".
   - D7's loopback login asks only for `start`, and the operator's user cannot signal `lymfarm`'s process.
   - Leases are still refused, so this is no exposure, but the claim is false. Add a stop request.

7. **LOW, D3 × D15: migrated peers have no node id.** D3 accepts a new key only "from the same node id", and a record from today holds none. Say that the id is filled at the first proven tailnet connection, and that a key change before then is refused.

8. **LOW, D1 × D8: `leave` does not say whether blocks survive.** It "removes this machine's peers". If blocks go too, the next join links a blocked machine again.

9. **LOW, D13 × D7: the swap way forward does not fit farm-user mode.** It says to start "through the unit with `lym peer join`". D7 starts a farm-user server by loopback login, with no unit, so a native farm-user machine with swap on has only the turn-swap-off route.

10. **LOW, D4 × D11: the first join on a WSL farm finds no one.** It has no feed until the Windows script has run again, so the round is empty, no key is pinned, and a second join is needed. State the order: `lym peer start`, the Windows script, then the join.

11. **LOW, D1/D5 × D15: "reads as joined" leaves two cases open.**
    - Whether the first `lym peer join` on such a record needs role flags.
    - Whether the record accepts an incoming `--ssh` link, given that it "learns no new peer" until a join.

12. **LOW, D12 × its criterion:** the criterion says the four retired keys are "dropped". `PATTERN-config-layers` keeps a retired key in a machine file and only warns, and three of these keys are normally set there. Reword it as dropped from hub files and warned of in machine files.

**Pairs checked**

- D1×D2 held, except the farm-user stop (6)
- D1×D3 held; peers are learned only after a join
- D1×D5 held; a rerun keeps the role
- D1×D8 broken (8)
- D1×D9 held
- D1×D11 broken (4)
- D1×D14 held; `lym peer start` starts nothing before a join
- D1×D15 unclear (11)
- D2×D6 held; a role change travels in the link
- D2×D12 held; both switches are needed
- D3×D4 held; two WSL machines each dial and learn
- D3×D5 held; an SSH-learned name is not taken over by another node
- D3×D8 broken (5)
- D3×D10 broken (2)
- D3×D15 gap (7)
- D4×D6 held; an inbound farm connection proves a learned key
- D4×D11 gap (10)
- D5×D6 held; the login holder opens both directions
- D5×D11 held; the far pin happens under the operator's login
- D5×D15 unclear (11)
- D6×D7 held; the restart waits for relayed runs and takes no new ones
- D6×D8 held; the link ends and granted runs finish
- D6×D12 held; hubs with the switch off are not named
- D6×D15 broken for SSH-only pairs (1), held on a tailnet
- D7×D11 held; the farm server takes its machine's key
- D7×D13 held in own-user mode, broken in farm-user mode (9)
- D7×D15 broken for a stopped server (3)
- D9×D15 held; the sum of caps becomes the pool
- D10×D15 held
- D12×D15 held; a migrated sender reaches only its old peers until a join
- D13×D14 held
- D14×D15 held on a tailnet

**Criteria and constraints**

- D12's criterion conflicts with the config pattern (12).
- The live trial's D15 step depends on finding 3 when Septim's server is down.
- The `farmwire` encryption constraint holds against D6 and D15.
- The other criteria and constraints hold.

Further tool calls: none.
