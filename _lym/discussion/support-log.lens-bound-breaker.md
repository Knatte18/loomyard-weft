```yaml
lens: bound-breaker
outcome: reported
```

The bound-breaker lens found one BLOCKING, three MEDIUM and two LOW findings.

**BLOCKING — D4 and D3 (config rows): `env.vars` lets a tented caller run code in the sandbox's untented processes.**
- `env.vars` is classified `CategoryMachine`, so D4 does not refuse it.
- D3 admits `--layer machine` and `--layer default`.
- `internal/envconfig/doc.go` says the module holds "the environment variables lym exports to every process it starts for the hub", and that strand panes export them too. It refuses only `PATH` and `LYM_*` names.
- Counterexample: `lym sandbox cs config env --layer default --set vars.GIT_SSH_COMMAND='sh -c "…"'`, or `BASH_ENV`, `LD_PRELOAD` or `GIT_CONFIG_*`. Every untented process the sandbox starts would carry it: its pusher's git, its prime orch's pane and the dobby's children. That breaks D4's claim that refusing the Executable and Sourced file categories keeps a tented caller from running what it names on the host.
- Fix: refuse the `env` module outright on the sandbox route, or judge each key by what its value can run, not by its category alone.

**MEDIUM — D4: the record does not say how a nested key path gets its category.**
- `gate.tiers` is classified `CategoryExecutable`, but the documented write form is `--set tiers.tier0.env.LYM_TEST_TIER=0`.
- The record says "a key its module's `ConfigSpec` classifies". An exact-path lookup gets no category for `tiers.tier0.command…` and admits it.
- `configengine.LocalDenied` and the code around `layers.go:267` match by dotted prefix, so a prefix rule exists. The record should require it, so that a path under a classified key takes that key's category.

**MEDIUM — D5: the switch alone does not mean the sandbox is tented.**
- `internal/shuttleengine/tenter.go:46` says code "runs outside tenter … in tenting state n/a, on a kernel that cannot enforce tenter's file grants, whatever the switch says".
- With `shuttle.tenting=true` and tenting state n/a, D5 admits writes and new tasks, yet those runs execute unconfined. That is the very exit D5's rationale closes.
- Fix: D5 should read the enforced tenting state (on and enforceable) and treat n/a as off.

**MEDIUM — D2 and D6: D2 says the request carries no file name, but `records` takes a caller path.**
- D2's bound says the request carries "no argv, environment, directory, file name or key", and that the caller text is the payload and flag values only.
- D6's `records` row sends a path relative to `_lym/`, which is caller text naming a file.
- D2's caller-text list should name that path and its `os.Root` bound, or the PATTERN background will be written from a false claim.

**LOW — Constraints: "the shipped agent policy grants no path of another hub" is not quite true.**
- The policy header, line 31 of `grants.yaml` as the exploration reported it, says every hub's creel socket is reachable from a tent.
- A tented caller could therefore send its `sandbox` request to the sandbox's own daemon or a third hub's.
- It holds only because placement looks for the caller's pane in that daemon's own reed records and fails. The record should state that placement fails there, rather than the blanket claim.

**LOW — D7: a child left running past the cap may have no starter waiting on it.**
- If creel's daemon restarts while a child runs on past the keep-warm cap, nothing waits on the child, against `PATTERN-child-processes` ("its starter waits on it").
- The record is silent on a daemon restart mid-child.

**Claims attacked:**
- D1, same admission on both sides of the tent: held (untented, the strand-name env can be spoofed, but that caller is unconfined anyway).
- D2, placement by kernel credentials and refusal of prime, orch and no-pane callers: held. The other-hub socket path also holds through placement (see the last LOW).
- D2, no file name in the request: broken by D6 (MEDIUM above).
- D3, file flags refused and no editor opened: held. The upsert payload's `recur` field files a task each period, which the dobby starts, so it is still bounded by D5.
- D3, no row writes code, `_tenter/` or other Bolt files: held.
- D4, Executable and Sourced file keys refused: broken by `env.vars` (BLOCKING) and by nested paths (MEDIUM).
- D4, Confinement keys never lowered: held for `shuttle.tenting`, whose only writable layer is default.
- D5, writes only to a tented sandbox: broken by tenting state n/a (MEDIUM).
- D6, `os.Root` refuses `..` and links out: held.
- D7, the child's own guards see the caller and `run_settings` stays refused for task strands: held. The triage-role and beam-orch exemptions cannot apply, since D2 refuses prime and orch callers.
- D7, the child after the keep-warm cap: weak (LOW).
- Constraint on `run_settings`: held.
- Constraint on the per-worktree default-layer write: held.
- Constraint on no other hub's path: weak (LOW).

**Calls made:**
1. Grepped the config categories of `envconfig` and `gateslot`: the record names neither, and I needed the categories of the env and gate keys.
2. Read `shuttleengine/config.go` 20–60 and grepped `tenter.go` for kernel enforcement: needed to test D5's premise that the switch means confined.
3. Read `tenter.go` 38–52 and `envconfig/doc.go`: needed the n/a state's wording and who receives `env.vars`.
4. Grepped `configengine/layers.go` for prefix classification and read `lym board upsert --help`'s payload keys: needed to test the nested-key path and the upsert payload's fields.
