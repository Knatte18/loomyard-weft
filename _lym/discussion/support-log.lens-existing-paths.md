```yaml
lens: existing-paths
outcome: reported
```

Task: trace the code that already writes, resets or reads what the record's decisions change, and say what survives.

## Findings

1. **BLOCKING, D13: the swap probe runs in the caller's cgroup before the unit starts, so swap still shuts the machine out.**
   - `UnitStarts.OwnUserServer` (`lymnet/farmserve/unitstarts.go`) has a `Probe` step, `probeOwnUser`. It runs from the process that starts the server: an operator shell under `lym peer join` or `lym machine start`, or the peer service under D7.
   - None of those sits under `MemorySwapMax=0`, so the probe sees swap with no limit and refuses. D13's way forward, "start through the unit with `lym peer join`", then loops.
   - The record must say that a start through the unit leaves the swap check to the server inside the unit, or judges the unit's own limit.
   - The server's later `restartAs` is an exec in the same process, so the limit survives an update.

2. **MEDIUM, D1/D8/D14: the shell guard's peer grant row names only the verbs that go away.**
   - `internal/shellguard/doc.go`: "The peer grant row … refuses lym peer approve and lym peer serve on."
   - After D14 the row matches nothing, and no row covers `lym peer join` (with `--trust-orch`, `--farm-for`) or `lym peer block --remove`.
   - D1 keeps the verb's own strand refusal, but the second guard lapses silently. The record gives `block --remove` no refusal at all, though it readmits a machine.

3. **MEDIUM, D1: `lym peer leave` stops processes that other paths start again.**
   - `keepAndStart` enables both units with `WantedBy=default.target` and lingering, so they return at boot.
   - `startPeerService` in `internal/machinecli/farmserver.go` starts the service whenever `record.PeerService` is set.
   - D1 says only "stops". Leave must also disable the units and clear that mark, or "its peer service does not run" breaks at the next boot or `lym machine start`.

4. **MEDIUM, D2/D7: `lym machine start` decides by accepted hubs, not by role.**
   - `startOwnUserServer` returns nil unless some peer has `len(peer.Hubs) > 0` and serving is on.
   - A machine that just joined with `--farm-for all` and has met no sender yet gets no server from it, while D7 starts one by role. The record does not mention this verb.

5. **MEDIUM, D7/D15: after the automatic upgrade, a farm-user server that is not running may have no starter.**
   - The farm user's own `lym` renders sshd's key lines (`lym farm keys`) and serves `start` (`lym farm entry <peer>`). It is a separate install that updates only through a running server, a deploy login or the setup script.
   - If that server is down when the operator's `lym` upgrades, the old farm-user `lym` must understand the new loopback key, and senders no longer log in to start it.
   - D15 promises that gate runs start again with no operator step. It should either have the policy present the local key in a form the old `lym` serves, or name the setup script as the step.

6. **MEDIUM, D3/D8: renaming a machine is not handled.**
   - `lym machine name` changes the name that offers carry. Record, links, meetings and D1's `--farm-for` and `--trust-orch` lists are keyed by name.
   - D3 covers a known name with a new key, not a known node with a new name. A rename leaves a stale entry, a second one for the same node, and lists that no longer match.

7. **MEDIUM, D12: a drop entry does not clear the machine layer, where these keys mostly live.**
   - `gate.farm.listen`, `gate.farm.ssh`, `gate.farm.transport` and `gate.farm.peers` all take a machine override, and `lym gate farm pair` writes `listen` there.
   - `PATTERN-config-layers`: "a machine file keeps it, so the module retires the key as a machine key, and its loader may warn of it with the unset as the way forward." D12 should state this.
   - The dropped board value also reaches machines of the hub still on an older build, whose farm use then ends until they upgrade. D15 does not mention it.

8. **LOW, D9: the RAM root and the Windows script follow the slot count.**
   - `SizeRAMRoot` uses the sum of the peers' caps, and `LackingRootSteps` names the Windows script when the size differs.
   - A pool changed by a join therefore changes the RAM root. On a WSL farm-user machine it asks for the script again. D9 should say the pool replaces the sum there.

9. **LOW, D14: creel's and the deploy's way-forward texts name removed verbs.**
   - `internal/creelengine/machinemail.go` and `internal/creelcli/slackbridge.go` name `lym peer join <machine>` and `lym peer approve`. The first now means something else.
   - `tools/deploy/release.go` names `lym gate farm pair`. The review criterion covers `docs/gate-farm.md` alone, not messages.

## Paths traced

- D1: `keepAndStart` units and lingering, breaks (3). `startPeerService`, breaks (3). Shell guard row, breaks (2). The Windows script's last step `lym peer start`, survives.
- D2: `startOwnUserServer`, breaks (4). `SyncPolicy` each minute rewrites the policy from the record, survives.
- D3: the record watch and `Kick`, survives. `RecordMeeting`, keyed by name, survives except on a rename (6).
- D4: a stale feed against the pass that ends links to unlisted addresses, survives, since D4 keeps known peers.
- D5: `SyncLinkLine` leaves other lines of `authorized_keys` alone, survives.
- D6: the listener's drain causes and the run bar read `gate.farm.listen`, replaced with the key. `cmd/lym/hubfacts.go` already skips a hub with the farm off, survives.
- D7: the release share each minute, survives. The process replacing itself on `ErrInstalled`, survives with D7's drain. Start of a stopped old farm-user server, breaks (5).
- D8: a pending offer returning after a revoke, survives, since pending offers go away.
- D9: RAM root sizing, unstated (8). The hub view's slots per peer, display only.
- D10: the mail carrier and the Slack approval, survives.
- D11: a farm-user server that takes the first caller's key, closed by D7.
- D12: reconcile on board files, survives. Machine files, breaks (7).
- D13: the probe before the unit start, breaks (1). `restartAs`, survives.
- D15: the deploy's serial floor from the listener's connected farms, survives.

## Tool calls

1. grep of `Farm.*` readers: my context held the keys, not who reads them.
2. `internal/machinecli/farmserver.go` and the record's readers: only summarized before.
3. `lymnet/farmserve/peerservice.go`: the service's loop and restart had not been read.
4. `internal/peercli/start.go` and the restart code: units and probe order had not been read.
5. grep of texts naming the old verbs and keys: my context held only the list of `.md` files.
6. `RunProbe`, `UnitStarts`, the shell guard doc and `lym machine` name handling: needed to confirm findings 1, 2 and 6.
