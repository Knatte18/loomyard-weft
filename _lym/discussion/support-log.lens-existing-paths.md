```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: these are the code paths that already read or write the state the decisions change, and whether each decision survives them.

**Findings**

1. **BLOCKING, D8 (and D9): revoked peers' ports and entries hang on the peer setup script's applied revision.**
   - `peerengine/record.go` keeps a revoke or a narrowing approval as a `RevokedPeer` with a `Setup` revision.
   - The pinned port stays out of other peers' reach "until a setup script of this revision runs".
   - `dropAppliedRevokes` frees it only once the revision in `lymdirs.PeerSetupAppliedName` (in `FarmPolicyDir`) reaches it.
   - D8 and D9 stop running the script per approval, so that revision never advances. Revoked entries and their ports then stay pinned forever, and new hubs or peers cannot reuse those ports.
   - Under D8 the keys command reads the policy at each login, so a revoked key line is gone at once. The revision gate should be dropped or redefined, and the record says nothing about it.
   - Evidence: `record.go` lines 55–98, 183, 320, 354; `lymdirs/dirs.go` lines 362 and 381–387.

2. **MEDIUM, D14: the server's pool is fixed at start and cannot follow "the sum of caps read from the policy at every lease".**
   - `farmserve/serve.go` builds `newScheduler(opts.Slots, …)` once from `Slots`/`NamedSlots`.
   - A restart after an update keeps the count the server started with.
   - `farmwire.QueueReport{Slots}` tells callers that fixed count, and `gateslot/chooser.go` reads it through `farmHasFreeSlots`.
   - `gatecli/farmssh.go` `offersSlots` drains and restarts a farm that "offers fewer slots than `gate.farm.slots`", using the handoff's `Slots`.
   - The record removes the key but does not say:
     - that the scheduler resizes live when an approval or revoke changes the sum, or else that the server restarts;
     - what replaces the `offersSlots` drain-and-restart path;
     - that the queue report carries the new pool.
   - As written, D14's "read at every lease" is met only for the per-peer cap, which `peerSlotsLocked` already enforces. The pool stays stale until the server restarts.

3. **MEDIUM, D9: the hub side still writes and names the Windows script.**
   - `gatecli`'s `updateFarmMachine` writes `farm-machines/<host>-<port>/lymfarm-setup.cmd` from `lym gate farm pair`.
   - `.lym/farm/lacking.json` makes every gate call print a line naming that hub-side script. The `packages` word answers the lack.
   - D9 moves the script to the farm machine, with packages approved and installed by the root step. The record does not say whether pair stops writing the script, or what the lacking line names instead. Left as is, the stale-copy fault the entry cites goes on.

4. **MEDIUM, D10: an old copy of the Windows script would delete the new logon task.**
   - Today's `lymfarm-setup.cmd` unregisters "any task whose action runs a `lymfarm-setup.cmd`".
   - A stale hand-copied script, the seen fault, run after D10 would remove D10's logon task if that task's action runs a script of that name.
   - D9's revision check works only inside the distribution's `lym`, after the Windows steps have already run. The record should name the task and script so an old copy does not match them, or state that an old copy is refused first.

5. **LOW, D10/D11: two starters for the own-user server.**
   - `machinecli/farmserver.go`'s `spawnOwnUserServer` starts a detached server with `cmd.Start` and waits for a ready line. It leaves a running server alone.
   - D10's systemd user unit would start the same server, and D11 says `lym machine start` starts it too.
   - A server that `lym machine start` started outside the unit makes the unit's own start find a server running and exit. That makes `Restart=` loop or marks the unit failed.
   - The record should say which one starter owns the server once the unit exists.
   - The release restart (`restart_linux.go` `restartAs`, `syscall.Exec` in place) survives under systemd.

6. **LOW, D8: an existing machine's policy directory is root-owned.**
   - `FarmPolicyDir` is the fixed `/var/lib/lymfarm-policy`, which today's root script made root-owned.
   - Until the new root step re-owns it, D8's direct writes by `approve` and `revoke` fail.
   - D9's revision check covers this only if approve names the root step when its write is refused. The record should say so.

**Paths traced**
- D8:
  - `peerengine` record writers (approve, revoke, serve, keep-off and `offer --ssh` all call `writeSetupScript`): survives, the plan drops the call.
  - Revoke and narrowing revision gating through `dropAppliedRevokes` and `PeerSetupAppliedName`: breaks (finding 1).
  - Readers of `FarmPolicyDir` (`farmserve` connection/entry/peers/prune/serve/dial, `viewcli/farm.go`, `cmd/lym/farm.go`): they still read right if the path stays; ownership breaks on existing machines (finding 6).
- D14:
  - Scheduler pool fixed at start, and the update restart keeping the count: breaks (finding 2).
  - Per-peer cap in `peerSlotsLocked`: survives.
  - `gatecli` `offersSlots` drain-and-restart and the handoff `Slots`: breaks (finding 2).
  - Chooser's `farmHasFreeSlots` from the queue report: reads stale (finding 2).
  - Throttle: survives, it is caller-side.
- D9: `gatecli` pair writing the `.cmd` and the lacking line: breaks or is left unsaid (finding 3).
- D10:
  - Old script's task removal: breaks (finding 4).
  - Release restart in place under systemd: survives.
  - `machinecli` own-user spawn: conflicts (finding 5).
- D13: `agentname.StrandNameEnv` refusal in `peercli` `refuseGrant`: survives.

Tool calls:
1. Grepped `gateslot/chooser.go`, `gatecli/run.go`, the policy-dir users and the `writeSetupScript` callers. Context lacked who reads slots and the policy and who rewrites the script.
2. Grepped policy and revision handling in `tenting`, `heddleengine`, `peerengine/record.go`, `farmserve/prune.go` and `lymdirs`. Context lacked how revoked peers' ports are freed.
3. Grepped slots in `farmserve` serve and scheduler, `machinecli/farmserver.go` and `gatecli/farmssh.go`. Context lacked whether the pool is fixed at start and how the hub restarts a farm over slots.
4. Read `farmserve/restart_linux.go` and grepped the `machinecli` spawn. Context lacked whether a release restart and the existing own-user start fit a systemd unit.
