```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checked each sentence the fix added or rewrote for claims about code, bounds or behaviour, against the code at HEAD.

1. **MEDIUM.** Changed text: D10 says the moved setter "takes the worktree location its caller hands it, the view's built through `hubgeom`". D3's new check says "A handed path passes only when `hubgeom` builds a hub geometry with a prime worktree from it".
   Summary: `hubgeom` builds no location or geometry from a path. Every `*lymcwd.Location` comes from `lymcwd`, and `hubgeom`'s exported functions only consume one.
   Evidence:
   - The only constructors are `lymcwd.Resolve`, `ResolveWorktree`, `NamedWorktree` and `ResolveWithin` (`internal/lymcwd/lymcwd.go:85,93,101,144`).
   - `hubgeom.ReconcileGeometry(l *lymcwd.Location)` (`internal/hubgeom/hubgeom.go:29`) and `PrimeWithoutGit(location *lymcwd.Location)` (`internal/hubgeom/autonomy.go:144`) take a location they did not build.
   - So D10's "never a directory it resolves through `lymcwd`" has no `hubgeom` path to stand on. D3's check also leans on an API that does not exist, and the sentence never says it is new.

2. **MEDIUM.** Changed text: D1 says "that refusal keeps a run's agent from starting the server or handing it a path". D3 says "so only a holder of the token hands a path, and D1's refusal keeps a run agent's session from running `open`".
   Summary: an untented run agent that holds the token can POST to `/hubs` itself, without running `open`. The refusal on the verb therefore does not keep it from handing a path.
   Evidence: D2's new bound says "A run's agent outside a tent is such a process: holding the token, it runs every D9 action and D12 board write". D3 makes `/hubs` an ordinary cookie-and-Origin POST that any token holder can send.

3. **LOW.** Changed text: D9 says "Each child starts in its own process group and registers with `runproc.ChildRecord` … the server removes the record once the child ends."
   Summary: `runproc` exports no way to remove a record, and `ChildRecord` is documented for a detached child. The removal is new work the sentence presents as existing.
   Evidence:
   - `internal/runproc/record.go:88-90` documents `ChildRecord` as "the record of a child a spawner has just started as a detached process".
   - The exported registration functions are `Register`, `RegisterOrch` and `IsRegistered` (`record.go:128,133,148`). There is no Remove, Unregister or Drop.

These claims hold:
- `holdReexec` and `proc.ReapInheritedChildren` (`selfexec/doc.go`).
- `hubregistry`'s `Live` read and the way forward in `Lookup`.
- `docs/tenter-network.md:134` on loopback.
- `gate.farm.enabled` read first (`farmroute.go:188`), and `GateHostKey = "gate_host"`.
- `throttle on|off [<farm-machine>]` with `--for` (`farmthrottle.go`).
- The autonomy write `autonomy=<level>` with `--why`, and `reedengine.RequestBarRefresh`.
- The confinement default-layer rule (`layers.go:87-89`).
- `Waiter` has no worktree, and `waiterOf` copies from `Holder` (`pool.go:268`).

I created no throwaway repository.

Tool calls:
- Read `farmthrottle.go` flags, `GateHostKey`, the autonomy setting form, `runproc`'s exported register and remove functions, and `hubgeom`'s exported functions. My context lacked their exact signatures.
- Read the location builders in `lymcwd` and `hubgeom`, removal functions in `runproc`, and the `setAutonomy` signature. These were needed to test the `hubgeom` and record-removal claims.
