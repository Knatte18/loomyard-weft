```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked each refusal, way forward, row and test the fix added for whether it can be reached and leads somewhere.

- **BLOCKING** — D2's removal points against D3/D4's `relaunch`.
  - Changed text: D2 now says reed "removes the record wherever it clears that binding: at a hold, at reconcile, at the repair of a conflicting binding, at a server rebirth". D3 now says "The broker resolves the target pane of an end or relaunch from the target strand's identity record", and D4 checks "ends or relaunches only strands it started, by the identity record's starter".
  - Summary: every strand that `relaunch` can target has already lost its identity record. So the new rule refuses every `relaunch`, and the criteria row saying "a `relaunch` of each kind ... is served within scope" cannot pass.
  - Evidence: `RelaunchStrand` refuses a strand that is not held ("strand %q is not held, so it is not relaunched", `internal/reedengine/hold.go:108-109`). `EndStrandProcess` clears the binding at hold (`hold.go:53`), which D2 now pairs with removing the record. A `replay` targets a strand whose pane died, whose binding reconcile or rebirth cleared (`internal/reedengine/reconcile.go:161-165`). That too removes the record under D2. The record is removed, so the starter is gone too, and D4's starter check for `relaunch` has nothing to read.
  - Way forward: keep the starter and identity of a held or unbound strand in a record no tent can write. Resolve the pane check only for `end` of a bound strand, and for `relaunch` check that the strand is unbound.

- **MEDIUM** — D3's refusal when no tenter is found names no way forward.
  - Changed text: D3: "It also refuses them while the host runner finds no tenter". D3 Bound: "The host runner's PATH is inherited from the daemon's starter, not the caller's".
  - Summary: the refusal names no way forward. The tented caller cannot clear it, since its own PATH is not consulted. The step that works is installing tenter on the PATH the dobby passes to creel's daemon and restarting that daemon from a host shell, or turning `shuttle.tenting` off. Neither is stated.
  - Evidence: the other refusals of D1, D6 and D7 each name the host shell or the grant. Today's no-tenter path for code runs names "install tenter on PATH on Linux, or turn shuttle.tenting off" (`internal/shuttleengine/tenter.go:84`).

- **MEDIUM** — D3's `paneId` mismatch refusal is a dead end for the orch.
  - Changed text: D3: "it refuses the request when `reed.json`'s `paneId` for that GUID differs from it, or when another `reed.json` entry shares that pane".
  - Summary: once a task's tent edits `reed.json`, nothing reachable from a tent can end or relaunch the affected strand, not even its orch. The orch is tented too, and the refusal names no host-shell step.
  - Evidence: D4 gives the orch end and relaunch over runs it parents, and no other path is stated.

- **MEDIUM** — D5's refusal of `PermissionMode` breaks a verb Scope says is served.
  - Changed text: D5: "It refuses a request that sets ... `AllowRawTmux`, `AwaitedShellPrefixes`, `PermissionMode` or `Requires`". Scope: "`lym shuttle await-forks`, `shuttle run`, `agent` and `open`, served by ungated `start`".
  - Summary: `lym shuttle open` forwards a caller-chosen permission mode, so inside a tent `open` with a permission mode is refused. The refusal names no way forward, and Scope still lists `open` as served.
  - Evidence: `internal/shuttlecli/open.go:89`, `shuttleengine.OpenSpec{..., PermissionMode: permissionMode, ...}`.

- **LOW** — the new Open risks line gives no way forward.
  - Changed text: Open risks: "A policy that grants a write or socket access over creel's hub socket directory to reach that socket is refused by D7."
  - Summary: the line says which policy is refused but not what the operator should grant instead. A grant on the socket file lapses whenever the dobby restarts the daemon and the socket is made anew. The grant that reaches creel's socket and passes D7's file and bind checks is `connect` over the directory.
  - Evidence: tenter's `"connect": landlock.AccessResolveUnix` and `"socket": landlock.AccessMakeSocket | landlock.AccessRemoveFile` (tenter repository, `internal/grants/grants.go`). A path that does not exist at the start gets no grant (tenter repository, `internal/grants/resolve.go:19`).

No throwaway repositories created.

Tool calls:
1. grep of the routed callers for the spec fields D5 now refuses. My context did not show which routed verbs set those fields.
2. grep again with field names alone. The first pattern only matched struct literals and missed plain mentions.
