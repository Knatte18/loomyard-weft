```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review: for each guard, refusal and branch the cards add, can it be reached, and does the site it guards recur somewhere unguarded?

Findings:

1. **BLOCKING** — Card 14 (inside `BootArea`) with Card 11 (`boot`) and Card 12 (`boot-session`): an in-pane `lym reed up` on a dead server deadlocks.
   - `Engine.ensureServerAndSessionLocked` runs under the worktree's reed op lock, a blocking file lock with no timeout (`internal/reedengine/lock.go:200-219`, `withOpLock` with `lock.AcquireWriteLock` on `<worktree>/.lym/<reedLockFileName>`).
   - Card 14 calls `BootArea` from inside that closure. That asks the supervisor's `boot` with the worktree.
   - Card 11's `boot` runs `lym area boot-session <worktree>` and waits for it. Card 12's `boot-session` runs reed's `EnsureSession` for the same worktree, which needs the same op lock.
   - So `boot` waits on `boot-session`, which waits on the lock the caller holds while it waits on `boot`. Card 14's own `TestArea` subtest ("`lym reed up` from a pane boots a killed server again") would hang.

2. **BLOCKING** — Cards 8 and 13, `LockHolder` in the start refusal and `stop` step 3: the creel daemon lock is followed through a link the agents can plant.
   - `LockHolder(lockPath)` resolves the inode of `<hub>/.lym/…/creel/daemon.lock` by plain path (`hubgeom#CreelGeometryAt`, `LockPath` under `fabriclayout.HubScratchDir`). That path is under the agent-writable hub root, and no `OpenBeneath` is used.
   - An agent can replace the file with a link to another hub's `daemon.lock`. `stop` then ends that other hub's creel daemon through `EndProcess`.
   - This is the D3 symlink rule's guarded site, recurring unguarded on the one path where a pid no record names gets signalled.

3. **BLOCKING** — Card 12's hub resolution (`FindAreaHub`, by area file only), used by Card 13's `stop`: with the area file gone, `lym area stop` cannot find the hub.
   - D2 makes a hub with no file but a live scope an area hub, and every refusal over it names `lym area stop` (Card 17).
   - `stop`, like every verb but `init`, resolves its hub through `FindAreaHub`, which needs the file to exist. That state cannot be reached.
   - Card 17's `TestArea` subtest ("area file removed … after `lym area stop`, every registry reader drops it") fails.

4. **MEDIUM** — Card 17 `RootCheck`: the exempt verbs still run the root pre-run's hub reads and writes.
   - The guard is installed only for non-exempt verbs. `lym area …` and `lym reed attach` therefore still run `seedStencils`, which resolves the cwd through `lymcwd.Resolve` and the agent-written `.lym-anchor` and seeds stencils under the hub (`cmd/lym/stencilseed.go`, `stencilSeedTarget`).
   - On a non-zero exit, `notifyExitAndSweep` loads `logger.yaml` layers under the hub (`cmd/lym/exitsweep.go:38-44`). Card 17 skips that only when `areaRefused` is set.
   - D7 says an exempt verb skips those steps' hub reads.

5. **MEDIUM** — Card 17, D7's machine-record walk: `hubregistry` still reads under area hubs before any check runs.
   - `Records.Live` reads `fabricengine.ReadShortname(BoltDir(entry.HubPath))` for every machine-record entry not in the area registry (`hubregistry.go:Live`). `Record` calls `entryGone`, which does the same for every other entry.
   - An area hub whose file exists but whose registry entry is not yet written (between `init` and `start`) still has its Bolt read by host daemons and by `liveHubEntries`. This happens before Card 17's per-entry skip in `runStart` or `hubsToSweep`.
   - No card guards these walks.

6. **MEDIUM** — D3 symlink rule, connects to an area hub's creel socket directory: host-side dials go to plain paths.
   - The host creel client and daemons dial `geom.SocketPath` with `net.Dial` (`internal/creelengine/client.go:102,119,132`, `server.go:165`, `creelcli/hubsverb.go:40`). For an area hub, that path lies in a directory the area can make and remove sockets in.
   - No card routes these through `DialBeneath`. Card 5 lists its users as only the supervisor, `stop`, attach and the forwarding read.
   - The supervisor-owned relay's creel mailbox (Card 23) connects the same way.

7. **MEDIUM** — Card 16, reedcli's attach branch: "is this an area hub" is decided by `FindAreaHub`, which looks at the area file only.
   - Take an area hub whose file was removed while a scope still holds a process. `lym reed attach` is exempt from `RootCheck`, so it falls through to today's attach: `EnsureSession`, hub reed config, the configured `tmux` and the watchdog spawn, all host-side.
   - D6 forbids exactly that.

8. **MEDIUM** — Card 22, `SlackGeometryOf`'s area branch: it fires on "area file exists or inside", narrower than D2's area hub.
   - With the file removed but a scope alive, the host relay and socket holders fall back to hub-derived paths. They then read the agent-writable setup and maps under the hub's `.lym/slack/`.

9. **MEDIUM** — Card 16, the `attach-scope` `wait` guard can refuse a legitimate attach.
   - `wait` is accepted only from the recorded parent of a recorded attach client.
   - `Attach` sends `wait` right after starting the child, and the child's `enter` records it. If `wait` arrives first, it is refused and the card gives no next step.
   - The card fixes no ordering, such as waiting for the child's `enter` or retrying `wait`.

10. **MEDIUM** — Card 18, the dobby and creel spawn-site refusals: the input the card names never reaches them.
    - From a host shell, Card 17's `RootCheck` refuses every non-exempt verb over the area hub first. That covers `lym creel inbox`, orch and beam starts, `--hub-path` through `GuardPath`, and the machine-start skip.
    - The card's own named input, "a creel client in another hub posting to it", "spawns nothing for that hub", as the card itself says.
    - Card 18's `TestArea` subtest expects the spawn-site way forward ("start them from a pane"). What it will see is `RootCheck`'s refusal.

11. **LOW** — Card 14, `BootArea`'s outside branch (running `lym area start --hub`): unreachable in the final tree.
    - Every host path into `hubgeom.ReedGeometry` for an area hub is refused or diverted before it: `RootCheck`, `GuardPath`, the `machinecli` skip, and Card 16's attach diversion. The card concedes the outside path is reached "by `lym area start --hub` alone".
    - Its condition (file exists or inside) is also narrower than D2's, as in finding 8.

12. **LOW** — Card 13 `stop` run from a pane, which `RootCheck` allows since `lym area` is exempt: it fails partway.
    - Step 2's `UnitsWithPrefix` and `StopScope` need the user bus, which is granted nowhere inside.
    - Step 4 targets only the host socket `/tmp/tmux-<uid>/<key>`, not the area's server.
    - The card neither refuses `stop` inside an area nor says what it does there.

Calls made:
- `grep` in `internal/reedengine/lock.go`, `lifecycle.go` and the creel packages: to confirm that the reed op lock is a blocking per-worktree file lock and to find creel's `net.Dial` sites. My context held only `ensureServerAndSessionLocked`'s "Locked" naming and no creel client dial code.
- `sed` of `lock.go:196-222`, `creelengine/server.go:160-170` and the cross-hub files: for the op lock's path (the worktree `.lym`) and the daemon's socket dial. My context lacked both bodies.
