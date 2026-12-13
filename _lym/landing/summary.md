# Drop the sandbox way forward from a refused creel write

A task session that writes another hub's hub-wide config is refused unless its own hub lists that hub in `creel.sandbox_hubs`.
That refusal named, as one way forward, listing the hub there.
For a write of the `creel` config the suggestion was wrong:
a hub listed as a sandbox still refuses a sandbox-permitted write of its `creel` config,
whose hub lists would otherwise let the writing hub's runs reach their own hub.

`hubWriteRefusal` in `internal/configcli/hubwide.go` now gives a refused `creel` write only the way forward of the operator or the hub orch writing from the prime worktree.
Every other module's refusal keeps the sandbox suggestion.
The `internal/sandboxhub/` row of the source tree in `docs/overview.md` now names the `creel` exception.

## Design decisions

- The `creel` refusal reuses the wording of the general task-session refusal, minus the sandbox clause,
  so the two differ only by the suggestion that cannot help.
- `TestDispatchLayers` gains a row: a `creel` write from a task session whose hub owns no sandbox is refused,
  and the refusal does not mention `creel.sandbox_hubs`.

## Merge danger

**Door:** two-way
**Blast radius:** config
