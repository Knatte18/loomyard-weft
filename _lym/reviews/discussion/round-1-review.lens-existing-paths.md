```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. Below are the existing code paths each decision meets, and whether its result survives them.

**Paths traced, survives or breaks**

- **D7, `LYM_STRAND_NAME` set to the caller's name:**
  - `configcli.realHubWriteGuard` → `hubWriteRefusal` (configcli.go:890, hubwide.go:81–107): survives. The sandbox permit admits the write and `creel` stays refused.
  - `boardcli.sessionOf` → `boardengine.checkTaskCreation` (runsettings.go:271–277, taskguard.go:59–87): survives. A sandbox-owner run may create tasks.
  - `boardcli` `run_settings` guard (`prepareEntrySettings` with `strandNameFromEnv`, cli.go:267/761/839/1248): survives. The child refuses a `run_settings` change, as the Constraint states.
  - `boardengine.UpsertTaskWithRecord` (recordupsert.go:30): survives. A run agent is refused a record replace, and D3 admits no record payload.
  - `tendercli.refuseCallerIn` → `refuseCaller` → `sandboxhub.RunMayWrite` (tendercli/cli.go:74–96, 144–153): survives.
  - `driftcli` `callerBy` → `checkParentCaller` for `drift defer` (amend.go:111–150, driftcli/doc.go:43–50): **breaks.** The check admits only an empty name, or an orch on the run's chain or its parent. A task strand of another hub is always refused, and there is no sandbox permit.
  - `loom resume` → `spawnDetachedDrive` (drivewiring.go:505–531): **breaks.** The detached `lym loom drive` gets no `Env`, so it inherits the child's environment, caller strand name included, for the rest of the run's life.
  - `hubevents.ActorFromEnv` (event.go:138–143): survives for the D7 child itself, whose events name the caller. It misattributes every event the inherited driver records, since that comes through the `loom resume` path above.
  - `shuttleengines.KeepWarm(dirs, strand)` in loom resume's wait (parkwait.go:56, access.go:76): survives. It reads the caller's role, which is the intent.
  - `shuttleengine.CodeRunConfinement`'s account lookup by strand name (tenter.go:75–77): degrades under an inherited driver. The foreign strand is not in the sandbox's reed state, so it falls back to a fresh launch's account. The record is silent about this.
- **D2, placement:**
  - `strandbroker.Placer` / `Place` reads the prime's reed server and that server's identity records (placer.go, place.go:15–38): survives. Another hub's daemon has no record of the caller's pane, so it refuses the request, as D2 claims.
- **D5, tenting state:**
  - `shuttleengine.Config.TentingState` over `tenterSeams.state` with `tenting.KernelEnforces` (tentingstate.go:22–39): survives. It is read on the host at each request.
  - Worktree-layer overrides of `shuttle.tenting` (configengine/layers.go:406–411, `ValidateWorktree` refuses Confinement keys): survives. A task worktree cannot make the prime's resolved state differ.
- **D4, path under a classified key:**
  - `configengine.coveringCategory` already gives a path its covering key's category (layers.go:406): survives. D4 can reuse it.
  - The only Confinement keys are `shuttle.tenting`, a bool (shuttleengine/config.go:39/91/160), and `creel.tented_slack_daily_bytes`, which the `creel` refusal already covers (creelconfig/config.go:59): survives.
- **D6, the `.lym/` root:**
  - The code worktree's `.lym` is a symlink to `<task>-weft/.lym` (ls of this task's worktree). `os.OpenRoot` resolves the root path itself, so the read survives.
  - D6 calls this root "`.lym/` of its code worktree". It is the records worktree's `.lym`, which holds `reed.json` (socket, strand guids, launch cmds, `tokenSha256`) and shuttle `login-held.json`. The bound's "logs and shuttle and shed state" omits these. This is an attack-surface matter for the handler or bound-breaker, noted here only.
- **D3, `tender pause` with no slug:**
  - `refuseOutsideOwnReach` refuses and the sandbox check then admits; `tenderengine` takes a foreign orch's pause down the delegated path (commit e1fe472e8): survives.
- **D7, daemon stop ending live children:**
  - Not traced. It is out of my tool budget, and the spawn paths above were the priority.

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md`, D3 Writes (`drift defer` with a slug) and D7 (strand name set to the caller).
   - Summary: the `drift defer` row can never succeed. The child's own caller check refuses every named session that is not the run's parent orch or an orch above it, and a sandbox-owner task strand is neither. D3's rationale ("The verbs' own guards still run in the child") does not notice this.
   - Fix: either the record lifts `checkParentCaller` for a `sandboxhub.RunMayWrite` caller, as commit e1fe472e8 did for tender, or it drops the row.
   - Evidence: `internal/driftcli/amend.go:111–150` (`callerBy`, `checkParentCaller`) and `internal/driftcli/doc.go:43–50`. A grep for `sandbox` in driftcli finds nothing.

2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D7 environment and D3's `loom resume` row.
   - Summary: `loom resume` on a halted run spawns a detached `lym loom drive` that inherits the child's environment. The sandbox run's driver therefore carries the owning hub's task-strand name in `LYM_STRAND_NAME` for the rest of its life.
   - Effects: every hub event it records names that strand (`hubevents.ActorFromEnv`), and its code runs resolve their account from a strand the sandbox's reed does not hold.
   - D7 states the strand name only as what "the child's own sandbox guards see", and never bounds its reach into processes the child leaves behind. D3 also says the driver is relaunched "through the sandbox's own reed", but `spawnDetachedDrive` is a plain detached exec.
   - Fix: the record states that the runner clears the strand name for processes the child detaches (or `spawnDetachedDrive` sets its own `Env`), or it states and bounds the inheritance.
   - Evidence: `internal/loomcli/drivewiring.go:505–531` (no `driveCmd.Env`), `internal/hubevents/event.go:138–143`, `internal/shuttleengine/tenter.go:75–77`.

Tool calls:
- Read `internal/loomcli/parentreview.go:310–325`, `internal/loomcli/circling.go:632–648` and `internal/hubevents/event.go:130–145`, to learn whether the strand-name readers that a driver inheriting the variable reaches were driver-side or CLI-side. The manifest had only their grep hits.

No throwaway repositories created.
