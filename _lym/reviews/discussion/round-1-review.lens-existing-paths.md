```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced what each decision's state, setting or file meets in the code that already runs.

**Paths traced, per decision:**
- **D1:** the board server registers in runproc under `HubOwner` (`internal/boardcli/serveopen.go:123`), and the hub-root teardown ends it (`internal/pairteardown/endsubject.go:46-50`). The new server sits in no runproc, so that teardown no longer reaches it or the child verbs it has in flight. **Breaks, silent.**
- **D1:** the state file and lock move to the per-user state directory, which a confined session cannot reach (PATTERN-lym-files). **Survives.**
- **D3:** creel's daemon start writes `hubregistry`, and each read is checked against the Bolt shortname record. **Survives.**
- **D6, holders:** `gateslot.Holder` carries `Worktree`, `Tier`, `GateKey` and `Started` (`internal/gateslot/pool.go:77-100`). **Survives.**
- **D6, local waiters:** `gateslot.Waiter` carries priority, tier, gate key, slots, pid and start, with no worktree (`internal/gateslot/priority.go:72-85`). **Breaks:** a waiting row has no slug or worktree, and its hub cannot be checked.
- **D6, run records:** `RunRecord` has `Carried`, `Build`, `BlockedBy`, `Host` and `Worktree` (`internal/gateslot/runlog.go:77-165`). **Survives.**
- **D6, farm queue:** the listener state record's `Queue` mirror holds `QueueHolder.Worktree` and `ExpectedSeconds` (`internal/farmlisten/state.go`, `internal/farmwire/runmessages.go:205-215`). **Survives.**
- **D8, task lookup:** `beam.gate_host` is read per task through `dobbyengine.LookupGateHost` → `lookupTaskSetting` up the chain (`internal/dobbyengine/tasksetting.go:154-156`). **Breaks:** writing the root's value does not reach a task or beam that sets its own.
- **D8, farm switch:** the board files' farm value and the gate route both read `gate.farm.enabled` first (`internal/hubgeom/beammodes.go:315-330`, `internal/gatecli/farmroute.go:188`). **Breaks:** "on writes `auto`" does not turn on a farm that `gate.farm.enabled: false` keeps off, and the switch then shows a state the gate does not follow.
- **D8, throttle:** the throttle record is machine-wide per farm machine and written by the verb (`internal/gatecli/farmthrottle.go`). **Survives.**
- **D10, autonomy setter:** `setAutonomy` resolves its directory through `lymcwd.ResolveWorktree`, and the reed bar refresh lives in the verb, not in the setter (`internal/beamcli/autonomytoggle.go`). **Breaks, silent:** the moved setter cannot be called from the `hubview` engine as it stands, and a view click does not refresh reed's bar.
- **D10, tenting layer:** a confinement key is set only in the default layer (`internal/configengine/layers.go:87-89`). **Survives.**
- **D12, VS Code:** the "board open" task and alt+shift+9 run `lym board open` (`internal/vscode/config.go:246-249`, `internal/vscode/keybindings.go:41`). **Survives**, since the verb stays.
- **D12, runproc:** `RoleBoardServer` stays recognised (`internal/runproc/record.go:56-58`). **Survives.**
- **D12, `board.html`:** the page picks file or live mode from `location.protocol` (`internal/boardengine/board.html:119-120`). **Survives**, provided the render drops the live branch.

**Findings**

1. **MEDIUM · design · D8.** The farm switch writes only the root's `beam.gate_host`, which is a per-task setting, and it ignores `gate.farm.enabled`.
   - A task's `run_settings` or a beam's own `beam.yaml` overrides the root, so "off" does not keep those runs on this machine. The spec says the switch "places every tier run on this machine".
   - While `gate.farm.enabled` is false, "on" writes `auto` but the farm stays off.
   - Evidence: `internal/dobbyengine/tasksetting.go:154-156`, `internal/beamsetting/beamsetting.go:1-3`, `internal/hubgeom/beammodes.go:315-330`, `internal/gatecli/farmroute.go:188`.

2. **MEDIUM · design · D6.** Local waiters come from queue tickets, but a ticket's `Waiter` record names no worktree or slug.
   - The "slug or worktree" column and the per-hub check have no source for waiting local runs.
   - A ticket file lives in the hub's slot directory, so its hub is known. Its run is not, and D6's acceptance test expects the waiting run to be named.
   - Evidence: `internal/gateslot/priority.go:72-85`; the gateslot doc says a Waiter record holds "its priority, tier, gate key and slot count".

3. **LOW · design · D10.** The shared autonomy setter takes a cwd directory and resolves it with `lymcwd.ResolveWorktree`. D3 says the view engine never imports `lymcwd` (PATTERN-cwd-resolution, told geometry).
   - The record says to move the setter but not that it must take a resolved location instead.
   - The reed bar refresh (`reedengine.RequestBarRefresh`) is in the hidden verb, not the setter, so a view click shows on reed's bar only at the watchdog's next push.
   - Evidence: `internal/beamcli/autonomytoggle.go`, the `RunE` body and `setAutonomy`.

4. **LOW · design · D1, D9.** The board server is registered under `runproc.HubOwner`, so the hub root's teardown ends it. The view server and its child verbs register in no runproc.
   - Removing or tearing down a hub, or a run's `EndSubject`, no longer ends a server process or a child verb that acts in that hub or run's worktree.
   - The record says only "its state file is its record" and gives no bound for this.
   - Evidence: `internal/boardcli/serveopen.go:123`, `internal/pairteardown/endsubject.go:46-50`, PATTERN-child-processes "Run process owner".

**Tool calls**
1. `gate_host` readers and `LookupGateHost`: the context lacked how D8's key is read per task.
2. Everything outside `internal/boardserve` that names the board server or its verbs: the context lacked D12's other users.
3. VS Code tasks, the board files' farm read, the task-setting lookup, the runproc role and `board.html`'s mode switch: the sites call 2 pointed to.
4. `HubOwner` and `RoleBoardServer` users, and `FarmEnabledKey` readers: the teardown path and the farm-enabled gate for D1 and D8.

I created no throwaway repository.
