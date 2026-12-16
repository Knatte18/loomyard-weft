```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens. Check that each sentence the fix added or rewrote holds against the code at HEAD.

**Findings**

- **LOW**: D7, the sentences "The child's environment names the caller only through its strand name … every variable other than `LYM_` ones that the daemon holds passes to the child, the caller hub's `env` exports included."
  - Summary: the two clauses disagree with each other. "Only through its strand name" is not guaranteed once the caller hub's `env` exports pass to the child, because an export's value can name the caller hub's paths.
  - Evidence: the same sentence admits that non-`LYM_` daemon variables pass through unchanged, and the D4 Rationale says lym exports `env` variables "to every process it starts". The wording was taken from the review's F8 fix. Narrowing it to "names the caller hub through its strand name and through any non-`LYM_` variable the daemon holds" would make it hold.

**Claims checked that hold**

- D3: `loom resume` wakes a parked driver or starts a detached `lym loom drive`.
  - `internal/loomcli/resume.go:163` calls `c.spawnGoDriver`, and `cli.go:237-242` wires that to `spawnDetachedDrive`.
  - `driverresume.go:103` holds `resumeParkedDriver`.
- D3: the driver's sessions use the sandbox's own tent policy and config. `AgentConfinement` is called with `cfg.BoltDir` loaded from the session's own location (`internal/claudecli/machine.go:377`, `internal/shuttleengine/tentaccount.go:238`).
- D6: a path that resolves outside the root fails. `go doc os.Root` says: "If any component of a file name passed to a method of Root references a location outside the root, the method returns an error", and "symbolic links may not reference a location outside the root".
- D6: `.lym` is a link to `&lt;task&gt;-weft/.lym`. `readlink` in the parent's context confirmed it.
- D6: `shuttle/` run directories hold `login-held.json` and `account.json`. The parent's `ls` confirmed it.
- D7: the strand name carries the caller hub's shortname. `internal/agentname/agentname.go:91-93` builds the name as `Shortname + sep + …`.
- D3's `drift defer` permit sentence matches the reach-then-permit order of `tendercli.refuseCaller` (`internal/tendercli/cli.go:74-96`).

No throwaway repositories created.

**Tool calls**

1. Grepped `internal/loomcli/cli.go` for the resume and driver wiring, and found the `AgentConfinement` callers: my context did not show how `loom resume` reaches the driver spawn or where the policy's `boltDir` comes from.
2. Ran `go doc os.Root` and grepped `internal/agentname`: my context held neither the `os.Root` documentation nor the strand name's format.
3. Grepped `internal/loomcli` for `spawnGoDriver` and the resume functions: to confirm `loom resume` itself calls the detached spawn.
