```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out, for cases where the proposed change is wrong or breaks something elsewhere.

**1. MEDIUM: D12, "A dropped offer removes its peer's key only when that key is marked…", with the bound "a flood there can push out a genuine offer until its next exchange" (F7, F8)**
- **Summary:** dropping an offer also destroys the key, so the next exchange does not restore what was lost.
- **Case:**
  1. The hub's operator has approved a WSL farm, so the hub's record holds the farm's discovery-made key. The farm side is not approved yet, so that key is still marked there.
  2. Any tailnet member sends 8 offers through the proxy. They share the Windows host's address, so the hub's offer is evicted from the 8-offer cap.
  3. The marked key is removed with it, and the next exchange makes a new one.
- **Result:** the hub now sees an offer "under an approved peer's name with other keys", which needs a new approval, and the pairing code has changed between the two yeses. An operator with more than 8 machines reaches the same state on a WSL farm with no attacker.
- **Evidence:** F8's proposal covers keys used by this side's approval or a handed-out token. It misses a key the other side already approved. `Approve` stores the peer's `PublicKey` from its offer (`internal/peerengine/record.go`), and `readOrMakeSigner` makes a new key once the file is gone (`internal/peerengine/offer.go`).
- **Possible change:** keep the key when an offer is evicted by the cap, and remove it on age alone or never.

**2. MEDIUM: D10, "the start that asked for the drain hands that server its pairing and never serves outside the unit" (F11)**
- **Summary:** this assumes the drained server ran under the unit, which is false on a machine being upgraded.
- **Case:**
  1. An own-user farm server that `lym machine start` started before the units existed holds the lock.
  2. `lym peer start` writes the unit and starts it.
  3. With the same handshake version, the unit's process hands over and exits 0, so the unit goes inactive and the server stays outside it. A later crash restarts nothing until the next start or reboot.
  4. With another handshake version, the old server drains and exits 0 as today. systemd does not own that process, so nothing it does triggers a restart.
- **Result:** if the unit's own process counts as "the start that asked", the text does not say whether it waits and serves. If a start beside the unit asked, nobody serves.
- **Evidence:** `handOff` returns no lock and no error once the running server joins (`internal/farmserve/handoff.go`), and `cmd/lym/farm.go` documents exit 0 both for that and for a drained server.
- **Possible change:** say how the first `lym peer start` takes over a server running outside the unit.

**3. LOW: D12, "It answers a connection only from an address that status lists for a peer of its own `UserID`" (F6)**
- **Summary:** the `UserID` check does not hold the stated bound, "Only machines of the operator's own tailnet user get an answer", on a tagged machine.
- **Case:** Tailscale assigns tagged nodes one shared "tagged-devices" user. A tagged machine would therefore answer every tagged node of the tailnet, and would never meet the operator's untagged machines.
- **Evidence:** this is from my knowledge of Tailscale. I did not check it here, and the status I saw on this machine does not show a tagged node.
- **Possible change:** treat a tagged machine as one without discovery, and name the token flow.

**4. LOW: D11, the WSL exception (F10)**
- **Summary:** a WSL machine that only sends work is told to become a farm.
- **Case:** a hub in a WSL distribution with no recorded mode runs `lym peer start`. It starts nothing and names the farm setup script as the missing root step, and that script creates the farm user and turns hibernation off. The one escape given is `lym peer serve on --own-user`, which also means serving.
- **Evidence:** steps 4 and 7 of `farmSetupScript` in `internal/gatecli/farmssh.go`. Before the fix such a machine recorded own-user mode and started its peer service.

**5. LOW: D11, "`lym machine start` starts the peer service too once `lym peer start` has run", and the same condition in D15 (F9, F10)**
- **Summary:** "has run" is ambiguous after the WSL exception, where the first run records no mode and starts nothing.
- **Case:** `lym machine start` or `lym peer join` after that run could start the peer service on a machine with no mode.
- **Possible change:** tie the condition to a recorded serving mode that `lym peer start` acted on.

Further tool calls: none.
