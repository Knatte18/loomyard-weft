```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I tried to break each claim, bound and ordering promise in the decision record.

**Claims I attacked**
1. D2 rationale, "modules reconcile in name order": **held**. `Modules` sorts by name (`internal/configreg/configreg.go:188`), so `loom` comes before `motif`.
2. D2, "the cross-module pass runs first, so no prune sees a key another module's table names": **held as a design**, but it conflicts with the Constraint on seeding (see claim 13).
3. D2, the `MoveKeys` semantics (null dropped, new path wins): **held**. See `internal/yamlengine/move.go:39,94-99`.
4. D2, "a second reconcile changes nothing": **held**. The stub's module is not registered, so no module turn touches it.
5. D3, "a header-only file is a present base, so an older build loads `tapestry` from template defaults": **held**. `pattern/PATTERN-config-layers.md:116` states it.
6. D3, "only the operator's `lym config reconcile --apply` removes the stub": **broken** (F1).
7. D3, "the stub holds no key, so a repeated pass finds nothing to move": **held in effect**. An older build's `lym config tapestry --layer default --set` can put a key back. The next pass then moves it, or drops it under D2's new-wins rule, which D2 already states.
8. D4, "`PrepareRunSettings` moves old names in memory at seed and in the profiles check": **broken against D5** (F2).
9. D4, "the block move and `ReinterpretJacquardBlocks` agree in either order": **held**. In the walk, `applyReinterpretations` runs after `ReconcileHubWideAt` (`internal/hubreconcile/walk.go:261,277`). The reinterpretation is also marker-gated.
10. D4, "the walk carries the change into `run_settings` and mails the orch": **held** (`walk.go:150-153,450-470`).
11. D5, "the default and worktree layers warn, naming `lym config reconcile --apply`": **broken for the default layer** (F1).
12. D5 bound, "nothing else triggers a reconcile": **broken** (F4).
13. Constraint, "`SeedDefaults` seeds `jacquard.yaml` and `motif.yaml` before the cross-module pass fills them": **broken** (F3).
14. Constraint, "an older build refuses a settings block naming `jacquard` or `motif`": **held** (`internal/configreg/runsettings.go:55-57`). Because `checkProfiles` is the profiles module's `CheckLoad` (`configreg.go:174`), the failure covers every strict load of profiles, not only "the profiles check".
15. D5 bound, "a default or worktree load never refuses on an old cross-module name": **held**. D1 drops the flat `discussion_*` names from `loom`'s table, so `refuseMovedKeys` (`internal/configengine/config.go:305-323`) no longer refuses them.

**Findings**

F1. MEDIUM · `consistency` · D3, and D5's warning text and bound
- **Summary:** plain `lym config reconcile --apply` never touches the board dir, so it cannot remove the hub stub or move a default-layer value.
- **Counterexample:** the operator runs `lym config reconcile --apply` from the prime as D3 says. `runReconcile` takes the no-layer branch and calls `ReconcileAll` on the worktree only. The stub stays, and so does a `discussion:` block an older build wrote into the hub's `loom.yaml`.
- **Correct command:** the default layer is reached only by `lym config reconcile --layer default --apply` from the prime. Today's default-layer warning already names that command.
- **Evidence:** `internal/configcli/configcli.go:587-596`, `internal/configcli/hubwide.go:200`, `internal/configengine/config.go:342-343`.

F2. MEDIUM · `design` · D4 against D5
- **Summary:** the board's write check calls the same `PrepareRunSettings` that D4 makes move old names in memory. A `run_settings` write holding `tapestry.implementer` would then be accepted and stored under `jacquard`, not refused as D5 requires.
- **Evidence:** `validateRunSettings` calls `configreg.PrepareRunSettings` and stores its moved output (`internal/boardcli/runsettings.go:217-235`). The seed paths call the same function (`internal/battencli/runsettings.go:43,49`, `internal/battenshed/seamchild.go:152`).
- **Fix:** the record must say which callers move and which refuse, or split the function.

F3. LOW · `consistency` · Constraints (hub base seeding) against D2
- **Summary:** D2 runs the cross-module pass before every module's turn, but the `SeedDefaults` seed happens inside the module's own turn. So the new hub files do not exist when the pass runs.
- **Clone and `lym fabric reconcile`:** both run `ReconcileHubWideAt` without `SeedDefaults`. On those paths the record does not say whether the pass creates `jacquard.yaml` or `motif.yaml` or skips the move.
- **Evidence:** `internal/configsync/configsync.go:506-529`, `internal/fabriccli/clone.go:73`, `internal/fabriccli/fabric.go:705`.

F4. LOW · `consistency` · D5 bound ("nothing else triggers one")
- **Summary:** the list of reconciles misses the single-pair reconcile, which runs `ReconcileAll` on one pair.
- **Evidence:** `Ensure` with `opts.Pair` calls `reconcilePair` (`internal/hubreconcile/walk.go:73,196-208`).

**Tool calls**
1. grep for callers of `PrepareRunSettings`, `LayerRunSettings` and `reconcilePair`: the manifest held their definitions but not their callers.
2. grep for `fabricengine`'s `Commit`: to check whether a worktree commit stages a deleted file. This was inconclusive and nothing above rests on it.
3. sed of `internal/boardcli/runsettings.go:205-235`, plus a grep of `commit.go`: the board write path's use of `PrepareRunSettings` was not in the manifest.
4. grep of `commit.go` for staging calls: same purpose as call 2, also inconclusive.

I created no throwaway repositories.
