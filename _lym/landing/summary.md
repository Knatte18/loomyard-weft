# areaengine: drop Scope, which no main package reaches

`areaengine.Scope` built the name of a per-process area scope, `lym-area-<hub key>-<kind>-<pid>.scope`.
No main package of the module calls it, because nothing makes such scopes yet: the area supervisor has not landed.
The test that holds every production function reachable from a main package failed on it.

The change removes `Scope` and the test rows that covered only it.
The scope-name test now pins the supervisor's scope name alone, as `TestSupervisorScope`.

## Design decisions

- `Scope` is removed rather than kept with an exemption:
  the supervisor that makes per-process scopes is not built yet, and it can add the builder back with its first caller.
- `ScopeKind` and its `pane`, `run` and `attach` constants stay.
  `IsScopeOf` and `ParseScope` still read the kind in a scope's name,
  so a hub still tells its own per-process scopes from another hub's.
- The package doc keeps the per-process name form, since the parser still recognizes it.

## Merge danger

**Door:** two-way
**Blast radius:** areaengine
