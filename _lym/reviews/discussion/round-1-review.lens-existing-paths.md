```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that write, reset or read the state each decision introduces or changes.

**Paths traced, per decision**

**D1**
- Creel daemon exits on a binary replace (`internal/creelengine/doc.go`), and the next dobby tick starts it again: survives.
- A tented creel client finding no daemon: `spawnDaemon` goes through `RefuseSpawnOutsideArea`, which refuses inside a tent (`internal/hubgeom/areaboot.go:87`), and that matches D1: survives.

**D2: identity record keyed to a pane**
- Write at strand add, resume and relaunch: all go through `launchStrandLocked` (`spawn.go:84`, called from `strand.go:426`, `strand.go:461`, `lock.go:113` and `hold.go:116`). Survives only if the record is written there; D2 names add and replay alone.
- Hold (`hold.go:53`) kills the pane and clears `PaneID` while keeping the strand: breaks, because the record is never removed.
- Server rebirth, `clearAllPaneBindings` (`reconcile.go:160-165`): breaks. Its own comment says reborn pane ids collide with stale bindings, and the identity records are never cleared.
- Reconcile and conflict clears (`reconcile.go:163`, `199`, `278`, and `clearConflictingPaneBindings`): break, for the same reason.
- Creel's sender placement through `reed.json` (`delivery.go` `worktreeStrands`): left unchanged by D9, which is consistent.

**D3/D4: `end` and `relaunch` act through `reed.json`'s `PaneID`**
- `killStrandPanes` (`strand.go:812-838`) kills the pane ids it reads from the worktree's `reed.json`. It limits them to the worktree's own tmux session, but within that session a tent-edited pane id stands: breaks D4.
- `RelaunchStrand` (`hold.go:94-127`) relaunches by GUID from the same table: same break.
- `clearConflictingPaneBindings` gives a shared pane id to the first entry in table order, and a tent writes that order: does not protect.

**D5: host runner drives the run**
- Existing `Attach`, `AttachIfLive`, `ProbeGated` and `AttachGated` re-join a run by driving its loop in the calling verb. A tented verb that still calls them would need reed in-process, which D6 replaces with the broker and D7 cuts off, or would race the host runner: breaks, and the record is silent.
- runproc teardown ends the runner registered under the slug: survives.

**D6: tent mark**
- The in-tent code paths that already read `tenting.Inside()` (`fabricengine/spawn.go`, `boardengine/spawn.go`): survive.

**D7: canary check at code-run confinement**
- `lym gate test` (`internal/gatecli/tenting.go:40`) calls `shuttleengine.CodeRunConfinement` in-process, from inside the tented session that runs the gate: breaks.
- `hubgeom.CodeRunConfiner` (webster and loom rename checks, drift, harden) runs in the same in-tent process: breaks.

**D8:** the in-process reed path outside a tent is unchanged: survives.

**Findings**

1. **BLOCKING · design · D7 (`decision-record.md` D7).** D7 creates canary sockets "from outside the tent" before every code-run confinement. The existing caller `lym gate test` resolves the confinement in-process inside the agent's tent (`internal/gatecli/tenting.go:40` → `internal/shuttleengine/tenter.go:45`), and so do the webster, loom, drift and harden confiners (`internal/hubgeom/coderun.go:15`). There, the canary must be made from inside the tent. A correct policy grants no write or socket access in `tmux-<uid>` or `/tmp`, so making the canary fails, and every gate run from a correctly confined session is refused or errors. The record is silent on this.

2. **BLOCKING · design · D3/D4 `end` and `relaunch` (`decision-record.md` D3, D4).** The scope check reads the starter from the identity record. The act then goes through reed, which targets the pane id stored in the worktree's `reed.json`: `killStrandPanes` kills `st` pane ids (`internal/reedengine/strand.go:812-838`), and `RelaunchStrand` launches into the strand by GUID (`internal/reedengine/hold.go:94-127`). A tent can rewrite `reed.json`. It can give its own child the pane id of the loom driver or of another strand it did not start in the same worktree session. It can also put the child's entry first, so that `clearConflictingPaneBindings`' first-writer rule (`reconcile.go`) clears the real owner's entry. A brokered `end` or `relaunch` of the child then kills or replaces that pane. D2 bans `reed.json` for placement only, and nothing bans it for the target of the act.

3. **BLOCKING · design · D2 identity record lifecycle (`decision-record.md` D2).** D2 writes the record at add and replay and removes it with the strand. Reed also kills a strand's pane and clears its `PaneID` while keeping the strand, at hold (`internal/reedengine/hold.go:53`), and on reconcile and conflict repair (`reconcile.go:163`, `199`, `278`). On server rebirth it clears every binding because "stale bindings [collide] with reborn pane ids" (`reconcile.go:160-165`). None of these paths removes or invalidates an identity record. D2 also does not name the record's key or say that the daemon checks the record's pane against its live pane pid. So after a server restart or a hold, a reborn pane id can carry a stale record that names another strand, its starter or an orch name.

4. **MEDIUM · design · D5 join and the existing attach paths (`decision-record.md` D5).** Shuttle's existing re-join verbs, `Attach`, `AttachIfLive`, `AttachGated` and `ProbeGated` (`internal/shuttleengine`), drive the run loop in the calling verb. That loop needs reed's tmux server. D5 moves the loop into the host runner and adds "join by its id", but does not say what happens to the tented callers of the existing attach verbs. Each must either become a broker join or be refused, or it would race the host runner's loop.

**Tool calls**
1. A grep for `PaneID` assignments and reed's resume and relaunch functions: the manifest lacked the paths that write a strand's pane id.
2. A read of `hold.go` 30–130 and `reconcile.go` 150–205: to see how hold, relaunch and rebirth reset pane bindings.
3. A read of `killStrandPanes` and the `launchStrandLocked` call sites: to check how `end` targets a pane and where panes are placed.

I created no throwaway repositories.
