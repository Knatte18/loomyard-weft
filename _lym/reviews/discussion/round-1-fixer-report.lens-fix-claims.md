```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checking each claim the fix added or rewrote against the code at HEAD.

- **BLOCKING.** The `webster` gate kind in D5 cannot be served under D5's own field list, and the "composes … as the in-process caller does today" claim is false.
  - **Changed text:** D5's refusal "`AllowRawTmux`, `AwaitedShellPrefixes`, `PermissionMode` or `Requires`", and the `webster` gate kind, "the host runner composes its `shuttleengine.GateSpec` … from the target worktree's own records, as the in-process caller does today".
  - **Evidence for the field clash:** webster's master spec sets `Requires: []shuttleengine.Requirement{shuttleengine.RequirementBackgroundWake}` and `AwaitedShellPrefixes: slices.Clone(masterAwaitedShellPrefixes)` (`internal/websterengine/runlevel.go:768-787`). Both are fields D5 refuses on every `start`. So the one gated kind Scope names as served for webster would be refused.
  - **Evidence for the composition claim:** the in-process caller does not compose a gate from records alone. `websterengine` renders the master prompt from webster's state (`RenderMasterPrompt`, `runlevel.go:763`). It builds the gate from in-memory batches, the parent branch and `deps.Gate` (`NewVerifyGate`, `runlevel.go:793-798`), and holds a state-mutation lease across the start. That does not fit a client-sent prompt plus a host-composed gate.

- **MEDIUM.** D5's closed field list leaves out `ModelChoice`, and it calls `ConfigRole` "the model choice".
  - **Changed text:** "`ConfigRole`, the model choice".
  - **Evidence:** `Spec` has a separate `ModelChoice` field, "the engine and the model, effort and version the run uses" (`internal/shuttleengine/spec.go:49-50`). `ConfigRole` is an `agentconfig.Role` (webster sets `agentconfig.RoleWebster`, `runlevel.go:778`). Under "no other" fields, a start cannot pick its model.

- **LOW.** What the gate kinds read is unpinned.
  - **Changed text:** "`webster` … reads the plan and webster's run record" and "`loom-step` … reads the run's loom record and the recipe row's gates".
  - **Evidence:** webster's gate reads batches, `deps.ParentBranch`, `deps.FrictionDir` and `deps.Gate` (`runlevel.go:793-797`). No "webster run record" appears there. Loom's gates come from wiring closures (`internal/loomcli/wiring.go:1051,1145`; the `gates func(part string)` parameter in `internal/loomengine/partsplan.go:60`), not from a record. Neither claim is cited.

- **LOW.** The support log states without a pin that a loom run's LLM driver runs tented.
  - **Changed text:** support-log Q9, "a loom run's LLM driver runs tented, so loom's agent steps and webster would refuse".
  - **Evidence:** I could not confirm how loom's LLM driver is launched. A grep of the loomcli spawn files found no shuttle launch. The fix found no pin for this either.

Claims that hold:
- tenter's `write` and `socket` access (tenter `internal/grants/grants.go`, `grantAccess`).
- A grant on a missing path grants nothing (tenter `internal/grants/resolve.go:19`).
- The shell probe tests by making a regular file (`internal/tenting/tenting.go`, `probeScript`).
- The attach entry points, `AttachIfLiveGated` included (`internal/shuttleengine/attach.go:42-80`).
- Hold, rebirth and conflict repair clear pane bindings (`hold.go:53`, `reconcile.go:161-165`, `clearConflictingPaneBindings`).
- The 128 KiB argv string cap (`MAX_ARG_STRLEN`).
- Nothing in the burler packages calls `StartGated` or `RunGated`, which fits Scope's "unverified" wording.

Tool calls beyond context:
1. `internal/webstercli/cli.go:160-200` and the gate lines of `internal/shedadapters/shuttle.go`: what webster's gated start passes; my context held only the line number.
2. A grep for `GateEntry{`/`GateSpec{` in websterengine, loomcli, sheddriver and shedadapters, plus `StartGated`/`RunGated` in the burler packages: where the gates are built.
3. `internal/websterengine/runlevel.go:760-800` and the loom gate sources: webster's master spec and gate composition.
4. `ModelChoice` in `spec.go`, and the loom driver spawn: the field list grep missed `ModelChoice`, and I needed to check the driver-tenting claim.

I created no throwaway repositories.
