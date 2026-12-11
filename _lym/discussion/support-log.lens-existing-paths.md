```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the code that already reads or writes what D1–D8 change. Two decisions break: D4 and the account move under D3.

**Findings**

1. **BLOCKING, D4 (and the `list` fields of D3): reed's recorded parent is the run's parent, not the strand that spawned the strand.**
   - D4 limits a task strand's `end` and `relaunch` to "strands whose recorded parent is itself", and D4 records a broker start "with itself as parent". It assumes reed's `Parent` names the spawning strand.
   - Evidence: `agentname.ParentEnv` (`LYM_PARENT`) is documented as "the full name of the session that spawned the worktree's run". The agentname package doc says the run's parent is "resolved at use as the orch role's name in that worktree … never read from the caller's environment".
   - `reedengine.AddSpec.Parent` feeds the same `LYM_PARENT` export (`internal/reedengine/panebin.go`), and `lym creel post --parent` reads it.
   - Effect: every strand of a task run records the orch as its parent. A writer's own fork or fixer never has the writer as recorded parent, so the task-strand `end`/`relaunch` scope is always empty.
   - Writing the caller into `Parent` would break the other path: the child's `--parent` mail would go to the writer instead of the orch.
   - Fix: the decision needs a separate "started by" field kept by the broker, or by reed beside `Parent`. The record should say that `Parent` keeps its meaning.

2. **MEDIUM, D1: nothing named restarts creel's daemon once tented sessions depend on it.**
   - Creel's daemon exits on a binary-replaced poll, and "the next verb starts the new one". A verb inside a tent may not start it (`hubgeom.RefuseHubDaemonFromSession`).
   - With tenting on, every LLM session, the orch included, is tented. After a deploy, the daemon comes back only when a host-side creel verb runs.
   - The one dobby start site found is `creelcli.StartHubDaemon` inside `ensureSlackRelay` (`internal/beamcli/dobbydeps.go`), and it runs only while the operator is away with Slack set up.
   - Today that gap stalls mail. Under D1 it stalls every strand start, fork wait and fixer start from a tented session.
   - The record treats the failure as "fails with the way forward", but no host process brings the daemon back on its own. A dobby tick that ensures creel's daemon, or a stated reliance on drivers' creel posts, is missing.

3. **MEDIUM, D3 `relaunch` vs the account move (Scope lists it as routed).**
   - `relaunch` is defined as replaying the stored line through `shuttleengine.RevivalWrap`.
   - The account move (`shuttleengine/accountrelaunch.go`, per exploration) relaunches the agent on another account. That is a different launch, not a replay of the stored line.
   - The request has no account field, so the routed verb has no broker path. Under D3's own rule it would refuse inside a tent, which contradicts the Scope list.
   - Either add a typed account field to `relaunch`, bounded to accounts the hub maps, or drop the account move from the routed list.

4. **LOW, D5: "registered under the target run's slug" has no slug for the orch's own worktree.**
   - D4 lets an orch start strands in its own worktree, and the prime has no slug.
   - `runproc` places such processes under `runproc.HubOwner`, or under the beam's slug for a beam orch (`RegisterOrch` rule in PATTERN-child-processes).
   - The record should name that owner. Otherwise teardown or `EndSubject` ends the runner under the wrong owner or misses it.

5. **LOW, D7 vs revival paths: the open risk names launches only.**
   - D7 also runs on every revival: reed's replay of all strand lines on a server restart (commit 2d556205b), tender resume and D3's `relaunch`.
   - A hub whose policy grants the socket directory therefore loses every replayed strand at the next `reed up`, not only new launches.
   - The open-risk line should say so.

6. **LOW, D7 in `shuttleengine.CodeRunConfinement`: "the hub's reed socket" is undefined where no hub reed exists.**
   - A gate run can be confined with no hub reed, for example in a standalone run. The record does not say what the check probes there, or that it skips.

**Paths traced, per decision**
- **D1:**
  - creel daemon binary-replace exit, then restart: **breaks** (finding 2).
  - Creel's `Delivery` over shuttle, in the daemon outside any tent: survives.
  - `RefuseHubDaemonFromSession` for a tented creel client: survives, by design.
- **D2:** peer placement through host `/proc` across tenter's PID namespace survives. The D5 host runner is not in any pane, so it is placed as `EXTERNAL`, and it makes no broker calls: survives.
- **D3:**
  - Wait mark (`shuttleengine/waitmark.go`): it is set by `Run.Wait` in the process that holds the run, which under D5 is the host runner. Survives, and the wait mark stays display-only.
  - Pause holds on sends: the runner's sends go through shuttle's guard. Survives.
  - Account move: **breaks** (finding 3).
- **D4:** reed's `Parent` field and the `LYM_PARENT` export, read by `creel post --parent`: **breaks** (finding 1).
- **D5:**
  - `runproc` End and teardown of the run's slug: survives for task runs, unclear for the prime (finding 4).
  - Daemon restart while a runner lives: the runner is detached, so it survives.
- **D6:**
  - The daemon and the D5 runner carry no `LYM_TENTED`, because the daemon starts only from a host. Survives.
  - `reedengine` env scrub does not strip the mark, which is irrelevant on host paths. Survives.
- **D7:**
  - Fresh launch: survives.
  - Revival, reed replay and tender resume: survive, but the open risk understates them (finding 5).
  - Gate tier commands under tenter use hermetic tmuxkit sockets in their own temp directory: survive.
  - The confinement case with no hub: unspecified (finding 6).
- **D8:** host-side verbs with no mark keep the in-process path. Survives.

**Tool calls**
1. Grepped `SetWaitMark` callers and hook verbs: my context lacked who sets the pane wait mark, and whether hook verbs inside a tent reach reed.
2. Read the `waitmark.go` doc head and listed the `hook-*` verbs: my context lacked which process sets the mark.
3. Grepped dobby and beamcli for a creel daemon start, and reedengine and agentname for `Parent`: my context lacked who restarts creel and what reed's `Parent` means.
4. Read `reedengine.AddSpec`, `agentname.ParentEnv` and the dobby's creel start site: these confirmed the meaning of `Parent` and the single conditional restart path.
