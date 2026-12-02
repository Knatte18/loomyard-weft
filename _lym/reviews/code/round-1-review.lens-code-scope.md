```yaml
lens: code-scope
outcome: reported
```

**Lens: code-scope. Every change traces to a decision, a forced edit or a test fixture, and every decision has a building change. I raise no scope finding.**

**Per change, the decision it traces to**
- `internal/yamlengine/move.go` (`AreaLeafMoves`, `MoveBetween`) and its tests: D2 (card 01).
- `configengine` `CrossMove`, `MovedAway`, `MovedAwayName`, and the refusals in `ValidateLocal` and `Set`: D2 and D5 (card 02).
- `configsync/crossmove.go`, the head-of-call pass in `ReconcileAll` and `ReconcileHubWideAt`, `pendingFiles`, `retiredStub`: D2 and D3 (card 07).
- `HubWideOptions.RemoveRetiredStubs`, and its use in `reconcileDefaultLayer` in `configcli/hubwide.go`: D3 (cards 07 and 08).
- `jacquard.yaml`, `motif.yaml`, `jacquard.go`, `motif.go`, `movedkeys.go`, and the changes to `loomengine/config.go` (`Config.Discussion` filled by `LoadMotifConfig`, `MovedAway`): D1 (cards 03 and 04).
- Module registration in `configreg.go`: D1.
- `AutonomyForcedSetting(module, key)` and the `reviewPerches` edit: forced by D1.
- `hubreconcile/walk.go`, snapshot coverage of cross-move modules (`snapshotConfig`): D3 (card 09).
- `appendMissing` in `walk.go`: forced by D2 and D3, because the pass and the owning module's turn can both report one file.
- `configreg` `MoveSettings`, `crossMoveTable`, `checkProfiles`, `CheckWrite`, `checkProfilesWrite`: D4 (card 06).
- `configreg` `PrepareRunSettings` refusals, `RetiredModules`, `CheckModuleName`, `CheckSettingKey`: D5 (card 06).
- `configcli` `checkModuleWrite`, `CheckModuleName` in `Command`: D4 and D5 (card 08).
- `configcli` `refuseMovedAwayEdit` in `editOne` and `copyStagedToHub`: the F4 amendment.
- `battencli/runsettings.go` in-memory moves: D4 (card 10).
- `battencli/wire.go`, `fabriccli/merge_verbs.go`, `weaverengine`, `loomshed`, `shuttleparity/seats.go` (`motif.yaml` and `jacquard.yaml` env segments), `shedrecipe`, `loomrecipe`, `heddleengine/glossary.md`, `contracts/*`, `docs`, `stencils`: D6 (card 05).
- `runprofile/template.yaml`, `reinterpret.go` (`delete(settings, MotifModule)`), `doc.go`: D4 (the template and `ReinterpretJacquardBlocks`).
- `pattern/PATTERN-config-layers.md` and `PATTERN.md`: D7.
- Test edits from `discussion:` to `friction:` or `driver:`, and the `envkit` and `boardcli` fixtures: forced by D1, since `loom` loses the `discussion` key and a fixture needs a different valid loom key.

**Per decision, the changes that build it**
- D1: the modules, templates, registration and move tables above.
- D2: the yamlengine helpers, `crossmove.go` and the `ReconcileAll` and `ReconcileHubWideAt` hooks.
- D3: the stub, the removals, `RemoveRetiredStubs`, and the walk snapshot.
- D4: the `configreg` moves, `battencli`, and `runprofile`.
- D5: the refusals in `configengine`, `configreg` and `configcli`.
- D6: the prose and reader renames.
- D7: the two PATTERN files.
- F4 amendment: `refuseMovedAwayEdit`.
- "Land config-version-skew first": an ordering decision with no code change owed.

**One observation, not a finding.** The `fix: trim the config Long text under its cap` commit also edits `configcli.go:524` and `:537`, dropping "with no editor" from the `--print` and `--unset` help lines. That is wording unrelated to any decision. It looks forced by the Long-text length cap that the added `jacquard` wording hit, but I did not verify the cap. At most this is a NIT, so I did not file it.

Tool calls: 1.
1. Read the `+`/`-` lines of diffs 016, 037, 009, 010, 034 and 039. My context lacked `fabriccli`, `envkit`, `boardcli`, `shedcli` and `webstercli`, and they turned out to be renames and fixtures only.

No throwaway repositories created.
