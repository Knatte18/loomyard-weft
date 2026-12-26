```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the three review proposals that were applied as proposed (F1, F2, F3).

no findings

- **F1** holds: the dobby hands lines to the autonomy module while the module runs (`handOrPost`, `internal/dobbyengine/module.go`), and it runs only when the level reads `on` (`stopclass.RunsModule`). "With auto on" is therefore right.
- **F2** holds: a budget-only result goes to `haltOnBudget`, which starts no fixer itself. If a parent merge then leaves a non-budget failure, the fixer path applies, which "only budget findings stand" does not contradict.
- **F3** holds: `admitCellWrite` is called only from the two call sites in `internal/configcli/configcli.go` (the `--set` and `--unset` paths), and it is what calls `hubgeom.ReconcileCellNames`.

I created no throwaway repositories.

Tool calls (6):
1. Grepped for `admitCellWrite` callers, because my context showed only its body.
2. Grepped the dobby's level checks, the intake rules test and `preset.go`, to see what gates the hand-off.
3. Read `internal/dobbyengine/module.go`, which was not in context.
4. Grepped the `ModuleDeps` wiring and `Runs`, to find what "runs" means.
5. Read `stopclass.RunsModule`, which was not in context.
6. Read `ReconcileCellNames` in `internal/hubgeom/hubgeom.go` and grepped the `hubreconcile` callers, to check that the walk is what starts.
