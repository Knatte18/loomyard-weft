```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: challenging the reviewer proposals the fixer carried out, F17 (keep the refusal as a backstop) and F18 (a `nilLegal` row for the new `Dirs` field).

**MEDIUM** — card 18, `_lym/plan/18-spawn-site-refusals.md`, the new sentence "It is reached where `Startable` answers true for an area hub: when the hub's area file exists and no area-registry entry lists it yet …, or when the per-user state directory cannot be opened."
Summary: under card 22's own plan, neither named input reaches `spawnDaemon` through the outbound worker. The claim that the refusal is reached there, and the reason it gives for keeping the refusal, may not hold.
Evidence:
- `outboundWorker.attempt` calls `hubs.Geometry(w.hubPath)` first and returns `codeHubUnreadable` on an error, before `Startable` or the spawn (`internal/creelengine/outbound.go:337-341`).
- Card 22 (lines 74 and following) says that outside an area, `creelcli.hubGeometry` takes an area hub's shortname and socket path "from its area-registry entry (`Records.Find`) … never from the Bolt record or the host temp root".
- So for an area hub with no registry entry, or with an unreadable state directory, `Geometry` has nothing to build from and the worker stops at `codeHubUnreadable`.
- Unverified: what card 22's `hubGeometry` does when no entry exists or `Find` errors. The card leaves that open.
Possible changes:
- Have card 18 say the refusal is a fail-loud wiring guard with no reaching input, like `DobbyStart`'s.
- Or name card 22's `hubGeometry` fallback that would let these inputs through.

**LOW** — the same card 18 sentence, which reads as the complete list of ways to reach the refusal.
Summary: `spawnDaemon` is also wired into the client paths. A host process whose location is an area hub reaches it there, so `Startable` is not the only gate in front of it.
Evidence:
- `internal/creelcli/cli.go:222` (`hubClient`) and `internal/creelcli/goclient.go:83` (`newGoClient`) both call `seam.spawn`.
- Card 17's `RootCheck` refuses those from a host shell first, except for exempt verbs.
- Card 18 still frames the refusal as backstopping `Startable` alone.

F18 (`OpenLayer *func(path string) (*os.File, error)` plus a `nilLegal` row): no case found where it breaks.
- `walkNil` checks `nilLegal[path]` before the kind switch, so the `ConfigDirs.OpenLayer` row skips the nil pointer (`internal/testkit/envkit/envkit.go:946`).
- A pointer field keeps `Dirs` comparable.

Tool calls:
1. Grepped the `seam.spawn` callers in `internal/creelcli` and read `walkNil`. My context had neither the spawn wiring nor `walkNil`'s body.
2. Read `newGoClient` (`internal/creelcli/goclient.go:60-90`) and `hubClient` (`internal/creelcli/cli.go:205-224`), to see which hub the client spawn paths resolve.
3. Grepped card 17 for "exempt". My context did not show card 17's exempt verb list.

No throwaway repositories created.
