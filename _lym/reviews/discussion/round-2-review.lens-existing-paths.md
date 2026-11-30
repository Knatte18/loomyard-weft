```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths the record's state changes run into, with the focus on turning an area on and off over a live hub.

**Paths traced, by decision:**
- D3, start refusal and stop, host tmux server: reed spawns it with `-L e.Socket()` from `lifecycle.go:636-643`, and D3 finds it by the host socket's `SO_PEERCRED`. Survives.
- D3, start refusal and stop, creel daemon: `creelcli/spawn.go:58` starts it detached with cwd at the hub, and D3 finds it as the holder of `daemon.lock`. Survives.
- D3, start refusal and stop, run pushers: `runpusher/start.go:174-210` starts them in the Bolt directory and registers them under `HubOwner`. Survives while their binary is the installed one; breaks after a deploy (F-B).
- D3, start refusal and stop, the per-hub reed watchdog (`reedengine/spawnwatchdog.go:39-75`): it is detached, registered in no `runproc` record and holds no lock D3 names. Breaks (F-A).
- D3, stop: the watchdog keeps running after `kill-server` and goes on loading hub reed config. Breaks (F-A).
- D3, the `/proc/<pid>/exe` identity against D6's deploy by rename (`tools/deploy/main.go:172-185`): after a deploy, a running process's exe reads as the old, deleted file. Breaks (F-B).
- D9, `RunScopedVia`/`RunTiedChild` (`gaterun/child.go:58-110`, `memorycap_linux.go:172-190`): the held child goes in the pane or run scope, and `killLeftovers`/`killMarkedLeftovers` signal inside the same domain. Survives.
- D9, `CapProcessMemory` on a pane shell sitting in the server's cgroup, which is the supervisor's scope and neither the launcher nor the server. Survives.
- D6, installed `lym` granted through its directory against the rename into that directory. Survives.
- D7, root pre-run (`cmd/lym/main.go:160-195`): the module hooks run after root's because of `EnableTraverseRunHooks`, so a first-step check runs ahead of them. Survives.
- D13 `window` against today's `termwindow.Open` (`termwindow.go:110-137`): it passes `--workdir <dir>` to Konsole, and on a non-zero exit the attach line ends in an interactive host shell. The shell is covered by D6. `--workdir` breaks D13's argument bound (F-C).
- D13 placement against `kwinplace.Spawn` (`child.go:111-140`): today's child takes `--hub-path`, uses the hub as its cwd and registers under the hub. D13 replaces it with `lym area place-window`. Survives.
- D12 relay against its double fork and `HubOwner` record (`slackengine/start.go:116-160`): D12 has the supervisor start it with that self-registration off. Survives.
- D8 creel daemon spawn: `cmd.Dir = hubPath`, `--hub-path`. Survives, given the outbound-worker rules.

**Findings:**

F-A — BLOCKING, design — `_lym/discussion/decision-record.md:92-97` and `:145-152` (D3's start refusal and `lym area stop`)
- **Summary:** D3 finds a hub's host processes only three ways: the host tmux socket's peer, the `daemon.lock` holder and `runproc` records. The per-hub reed watchdog matches none of them, so it runs on outside the area through the start and survives `lym area stop`.
- **Why it matters:** it is a host `lym reed watchdog --hub-path <hub>` that loads the hub's reed config, which agents write, and drives an engine over the hub. It also holds the single-instance lock, so the watchdog `boot` starts inside the area loses that lock to it.
- **Evidence:**
  - `internal/reedengine/spawnwatchdog.go:39-75` spawns it detached with `cmd.Dir = hubPath` and no `runproc.Register`.
  - `internal/reedcli/watchdog.go:347-352` runs `reedengine.LoadConfig(dirs, "reed")` and `reedengine.New`.
  - `internal/reedcli/watchdog.go:716-718` names the lock `reed-watchdog.lock`.
- **Fix:**
  - In D3, find host processes by kernel facts alone: every process whose `/proc/<pid>/exe` is the installed `lym` and whose canonical cwd lies under the hub root, outside the area's scopes. At least add the holder of the watchdog's `reed-watchdog.lock`.
  - Have `lym area stop` end those processes before `kill-server`.
  - Extend the D3 criterion: no host watchdog of the hub lives after `lym area stop`.

F-B — MEDIUM, design — `_lym/discussion/decision-record.md:95` (D3: "whose `/proc/<pid>/exe` is the installed `lym`")
- **Summary:** after a deploy, a host lym process still running the old binary does not match the identity test, so the start does not refuse it and `lym area stop` does not end it.
- **Why:** the deploy installs by rename, and `/proc/<pid>/exe` of a process started before it then reads `<install path> (deleted)`, not the installed `lym`. Examples are a pusher, or a dobby that does not exit when its binary is replaced.
- **Evidence:** `tools/deploy/main.go:172-185` (`installBinary` renames over dest, and "a running process keeps the old file").
- **Fix:** in D3, match an exe whose path is the installed `lym`'s path, with or without the kernel's ` (deleted)` suffix. Add a D3 criterion: a host lym process started before a deploy by rename is refused at start and ended by stop.
- **Unverified:** whether dobby exits when its binary is replaced; I did not read dobby's loop.

F-C — LOW, consistency — `_lym/discussion/decision-record.md:451-452` and `:482` (D13 `window`)
- **Summary:** D13 does not say what the `window` verb passes as Konsole's working directory, and today's path passes the worktree path to Konsole as `--workdir`.
- **Why it matters:** D13's bound says nothing from the area reaches Konsole's arguments but the worktree's name. Today a host Konsole resolves that path itself, following an agent-planted symlink, before the attach's `fchdir`.
- **Evidence:** `internal/termwindow/termwindow.go:130-137` (`konsoleArguments`: `--workdir dir ... bash -lc attachLine`).
- **Fix:** in D13, have the verb give Konsole the area state directory, or no directory, as `--workdir`, and leave entering the worktree to the attach's `fchdir`.

Tool calls:
1. Listed every `proc.Detach` caller against every `runproc` registration, to find detached hub processes D3's record-based search misses; the manifest held only some spawns.
2. Read `reedengine/spawnwatchdog.go` and the detached spawns in `shedverbs/loopkeeper.go` and `fronttask/hub.go`, to learn what the unregistered spawns start.
3. Located the watchdog's files and lock, to see whether D3 could find it through a lock it names.
4. Read the reed op lock in `reedengine/lock.go` and the outline of `reedcli/watchdog.go`, to see the watchdog's config reads.
5. Read the watchdog's lock name and its `LoadConfig` call in `reedcli/watchdog.go:340-356, 716-718`, to confirm it reads hub config host-side.
