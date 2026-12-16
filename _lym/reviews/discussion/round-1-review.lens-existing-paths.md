```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that meet each state the record introduces or changes.

**Paths traced, per decision**

- D8: peer setup revision and parked revoked ports, `peerengine.Revoke` (`internal/peerengine/record.go:315-345`), `Approve`'s hub-drop branch (`record.go:180-186`), `dropAppliedRevokes` via `ReadRecord` (`record.go:98`, `setup.go:83-100`). **Breaks** on a machine whose older root step's `authorized_keys` is still in place.
- D8: every locked record change raises `Setup` and rewrites the script. Paths: `Approve`, `Revoke`, `SetKeptOff`, `SetServing`, `storeSetupDestination` (`record.go:181,333,395,427`, `setup.go:73`). **Breaks**: the record says nothing about whether these still raise the revision D9 compares against.
- D8: the policy writer `writePolicy` (`policy.go:92-117`) and today's root step, which creates the policy directory operator-owned (`setup.go:274`). **Survives**. D8's premise that an older root step made the directory root-owned does not match today's script.
- D8: the policy readers `farmserve` `entry.go:36`, `peers.go:51`, `dial.go:309`, `prune.go:60`, `viewcli/farm.go:52`, plus the new keys mode reading the same file. **Survives**.
- D8: the own-user link line in the operator's `authorized_keys` (`peercli` revoke → `SyncLinkLine`, `verbs.go:231`). **Survives**.
- D9: the hub-side writer of the Windows script, `gatecli/farmmachine.go:167-181` (`renderFarmSetupScript(port, installed)`). D9 removes it, so this **survives**. But the peer setup script's missing-farm-user refusal still points at "the farm setup script that `lym gate farm pair` writes on a sender" (`setup.go:265-267`), and the record is silent on it.
- D10: own-user server starters. `machinecli` `startOwnUserServer`/`spawnOwnUserServer` (`machinecli/farmserver.go:40-80`, `start.go:225`) is named by D10, so it **survives**. The self-restart `restartAs` uses `syscall.Exec` and keeps the pid (`farmserve/restart_linux.go`), so it **survives** under a unit.
- D10: the handoff drain for another handshake version (`farmserve/handoff.go:3,172-184,197`), where the server exits once idle. **Breaks**: the record sets no unit restart policy and never says which starter brings up the new server.
- D14: the hub handoff's slot count `farmwire.Handoff{… Slots: cfg.Farm.Slots}` (`gatecli/farmssh.go:621`), the drain for more slots (`handoff.go:184`) and `gateslot.FarmSlotsKey` (`gateslot/keynames.go:73-75`). **Survives**: D14 removes all three.
- D14: the hub reads the farm's slots from the queue report (`gatecli/farmroute.go:122`, `gatecli/farm.go:722,781`, `hubview/farm.go:229`). **Survives**, since D14 has the queue report carry the current pool.
- D14: the policy's per-peer `Slots` (`policy.go:83`, `viewcli/farm.go:60`). **Survives**.
- D12/D13: the per-name peer key `ensurePeerKey(dirs, peer.Name)` (`offer.go:157`, `record.go:172`) shared by a pending offer, D12's expiry removal and an approval. **Breaks**.
- D13: `Approve`'s no-token refusal "has no offer on this machine … approve with its token as `--offer`" (`record.go:150-153`). **Survives** as long as D13 replaces it. The record implies that and does not name it; no finding.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md` D8
   **Summary:** "A revoke frees its peer's pinned ports at once … the setup revision no longer gates it" fails on a machine whose last root step predates D8.
   - That machine's `authorized_keys` still holds the revoked peer's line: `restrict`, `permitlisten` on its ports and the forced command. The old script writes it (`setup.go:285-290`), and `peercli` itself says the key stays until root reruns (`verbs.go:239`).
   - Today `withRevokedPorts` keeps those ports out of `pinHubs` until the applied revision catches up (`record.go:182-186,333-334`, `setup.go:83-100`).
   - Freed at once, they can be pinned to a new peer while the revoked peer's old line still lets it listen on them.
   - The hub-drop branch of `Approve` parks ports the same way, and D8 is silent on it.
   - **Fix:** keep the parked-port rule until the applied revision carries D8's drop-in, or state that bound.

2. MEDIUM · design · D8/D9
   **Summary:** the record never says whether a policy change still raises the setup revision D9's rerun rule compares against.
   - Today every locked change on a farm-user machine raises `Record.Setup` and rewrites the setup script: approve, revoke, keep-off, serve and destination (`record.go:85-86,181,333,395,427`, `setup.go:73`).
   - The script embeds the policy and the `authorized_keys` text (`setup.go:244-290`).
   - D9 says "the script reruns only for a new revision" and "a `lym` whose setup needs a later revision names the root step". If approvals keep raising `Setup`, every approval still asks for a root step, which undoes the goal of D8 and the entry.
   - **Fix:** state that the root-step revision is decoupled from policy changes and that the script no longer carries the policy or keys.

3. MEDIUM · design · D12
   **Summary:** D12's expiry rule "an expired offer removes the key made for it" can delete a live key.
   - Keys are one file per peer name (`ensurePeerKey(dirs, peer)` → `peerKeyFileName(peer)`, `offer.go:151-157`), and `Approve` reuses that file (`record.go:172`).
   - Case: a pending offer from X makes the key. The operator then approves X through D17's `--offer` path, which reuses the key, or X approves this machine's offer that carries the key. When the pending entry then expires, the approved link's key is removed.
   - **Fix:** state that expiry removes a key only when no approved peer and no live pending offer of that name holds it.

4. MEDIUM · design · D10
   **Summary:** D10 says nothing about how the new units meet the farm server's existing drain and handoff.
   - A server drains and exits for a server of another handshake version (`handoff.go:3,172-184,197`).
   - Under a systemd unit, an exit on drain either is restarted by the unit, racing the starter that sent the handoff, or is not restarted, leaving no server until something starts the unit.
   - D10 makes the unit the one starter but names neither the unit's restart policy nor who starts the replacing server after a drain.
   - **Fix:** name the restart policy and that the replacing start goes through the unit.

5. LOW · consistency · D8
   **Summary:** the premise "a machine whose policy directory an older root step made root-owned" does not match the existing script.
   - Today's peer setup script creates `/var/lib/lymfarm-policy` owned by the operator (`setup.go:274`, `install -d -m 0755 -o &lt;uid&gt; -g &lt;gid&gt;`).
   - `writePolicy` already writes the policy directly (`policy.go:100-117`) and returns `PolicyAwaitsSetup` when the directory is missing.
   - D8's "write refused" case therefore has no existing producer, while the missing-directory case D8 does not name is the real one.
   - **Fix:** restate the bound for a missing directory, or drop the case.

6. LOW · design · D9
   **Summary:** the peer setup script's way forward for a missing farm user names the hub-side writer that D9 removes.
   - The refusal says "run the farm setup script that `lym gate farm pair` writes on a sender" (`setup.go:265-267`).
   - D9 has the farm machine's own `lym` write the Windows script and the hub stop writing it (`gatecli/farmmachine.go:167-181`), so that way forward points at nothing.
   - **Fix:** D9 names the new way forward, `lym peer start`, which prints the script.

No throwaway repositories created.

**Tool calls**

1. A grep across `peerengine`, `farmserve`, `viewcli` and `gateslot` for setup-revision, policy and slot paths: the manifest lacked their callers and readers.
2. `internal/peerengine/record.go` at `Approve`, `Revoke`, `SetKeptOff` and `SetServing`: the manifest held only `setup.go`'s side.
3. `internal/peerengine/policy.go` `writePolicy` and `internal/peercli/verbs.go`'s revoke note: needed to see how the policy is written today.
4. A grep for the Windows script writer, the own-user server starters and slot readers: the hub-side writer and the starters were not in context.
5. A grep for slot count passing plus `internal/machinecli/farmserver.go`: needed the existing own-user start path D10 replaces.
6. `internal/farmserve/restart_linux.go`: checked whether the self-restart survives under a unit.
