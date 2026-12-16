```yaml
lens: existing-paths
outcome: reported
```

Review of the two discussion files through the existing-paths lens: does each decision's result hold up against the code that already writes or reads the same state?

**Findings**

1. **MEDIUM**, D5 (and the D2 bound that writes go only to a tented sandbox): D5 checks only the stored `shuttle.tenting` switch. Whether sessions actually start inside tenter is decided by the tenting state, so the switch alone can be wrong.
   - `internal/shuttleengine/doc.go` defines three states (on, off and n/a) through `Config.TentingState`. In state n/a, "every session, revival and code run starts unconfined whatever the switch says".
   - The same doc says: "With the switch on and no lym binary to run tenter, the session starts without tenter after a warning."
   - `CodeRunConfinement` in `tenter.go` (around lines 40-52) also returns no confinement in state n/a.
   - Fix: D5 should admit a write only when the sandbox's resolved tenting state is on, read through the shuttle engine's own state answer, not the raw key. The record should say this.

2. **MEDIUM**, D5 together with the `tenting=true` exception: turning the switch on does not confine sessions that are already running.
   - The restart path (`tentingrestart.go`, which reads `tentingNow`) moves a running session into tenter only once that session is idle.
   - doc.go says a refused restart check "leaves the session running as it is". An unapproved or refused `_tenter/` policy is one way to get that refusal.
   - So right after a brokered `config shuttle --set tenting=true`, D5 admits writes such as board upsert, `loom resume` and `tender revive`, while the sandbox's live sessions may still run unconfined.
   - The record says nothing about this gap. Either D5 states it as part of its bound, or D5 also requires that the sandbox's running sessions were launched inside tenter. The run record keeps that fact.

3. **LOW**, D3's `board promote --account`: the flag can never succeed through this route.
   - `refuseRunSettingsCaller` in `internal/boardcli/runsettings.go` refuses "a run_settings, profile or account change" from any slug-bearing non-orch session, and the brokered child always carries the placed task strand's name.
   - The table admits a flag whose every use is refused. Drop it from the row, or note that the child's guard refuses it.

4. **LOW**, D7's child environment: the record leaves out that the child's environment is the daemon's whole environment.
   - The record says "the daemon's own, with the strand-name variable set". This matches the existing broker start in `handlereffects.go:140`: `cmd.Env = append(os.Environ(), StrandNameEnv=...)`.
   - That environment belongs to the owning hub's daemon, so the child acting in the sandbox inherits the owner hub's process environment.
   - That is harmless today, since lym resolves the hub from cwd, not from the environment. The record could state that no `LYM_*` variable selects the hub, which agent 3's research found.

**Paths traced, per decision**

- **D1 / D2:**
  - The strand-name environment variable is read by `sandboxhub.RunMayWrite`. Through the host child it now reads the placed name, so the permit is more trustworthy. Survives.
  - The `env -C` untented route is unchanged. Survives.
- **D3:**
  - **Board writes:** `boardcli.sessionOf` → `cfg.SandboxOwnerRun` → boardengine task create. Survives.
  - **run_settings changes:** `refuseRunSettingsCaller` refuses them for a task strand. Survives, and confirms the record's fact. Finding 3 covers the `--account` flag.
  - **Tender:** `tendercli.refuseCallerIn` → `refuseOutsideOwnReach` → sandbox permit fallback. Survives.
    - An existing quirk: `refuseOutsideOwnReach` compares only the slug, not the shortname, so a caller whose slug equals a sandbox pair's slug passes as "own pair". That is harmless, since the sandbox permit admits it anyway.
  - **`drift defer <slug>`:** driftcli doc says amend and defer act "from any worktree of the hub", so running it from the prime works. Survives.
  - **`loom resume` in the sandbox task worktree:** the child is untented, so loom's tented branch is not taken. Survives.
- **D4:**
  - **Hub-wide config writes:** `hubWriteRefusal` still runs in the child, as a second layer behind the creel refusal. Survives.
  - **Confinement key:** it is closed to every layer but default, through configengine's category closure. So only `--layer default` can carry a tenting change, and D4's check covers it. Survives.
- **D5:**
  - Reading the switch goes through `tentingNow` / `LoadOrTemplate`. That reads the stored value right, but not the effective state. Breaks; see finding 1.
  - The restart on a switch change, and its refusal path. Breaks; see finding 2.
- **D6:**
  - The records worktree is read in-process. No existing writer conflicts, since the read is read-only and concurrent writers only replace files. Survives.
- **D7:**
  - Child environment and logging, matched against the existing broker spawn: survives. Finding 4 covers the environment.
  - The keep-warm cap: driftcli reads `shuttleengines.KeepWarm` by strand name, and the child has the caller's name. Survives.

**Tool calls**

1. `internal/tendercli/cli.go` lines 60-160: the context lacked tender's caller guard.
2. `internal/shuttleengine/config.go` (`tentingNow`) and an enforce grep: the context lacked how the switch is read and enforced.
3. `shuttleengine/doc.go` lines 120-140 and `tenter.go` lines 40-52: the context lacked the tenting states and the restart-refusal behaviour.
4. A grep of `strandbroker/handlereffects.go` for the child environment, and of the loomcli/driftcli caller guards: the context lacked how the broker child's environment is built.
5. A grep of driftcli's doc for `defer`: the context lacked where defer may run.
