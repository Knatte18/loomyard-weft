```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round-1 fix change set. Nothing was edited.

Callers of the changed behaviour hold. I found no test that passes with its defect in place.

1. **LOW**: `internal/loomshed/dependencyawait.go#showOverCap`. The over-cap Stuck can still be lost to a crash before the status write, which is one of the cases F2's premise names.
   - `p.mark` commits `RealignOverCap = ""` before the Stuck is returned. A process that dies between that commit and the engine's status write re-enters with `Merged` true and no key, so it routes. On a clean gate that is Done, and the report is never named.
   - The same happens if the context ends during `p.mark` and the engine then drops the outcome. I did not check what the engine does there.
   - The window is much smaller than before, and it is what the reviewer proposed. Closing it needs an acknowledgement after the status write. If it stays, the fixer-report should name it as a residual.

2. **LOW**: `internal/loomshed/dependencyawait.go#keptRealignedMark`. A crash inside the decision verb leaves uncommitted writes that clearing the mark does not undo.
   - F1's window includes a death after `beginAmendment` or `deps.append` and before `deps.commit`. The amendment record then already holds this call's titles, uncommitted, and the decision record may hold the entries.
   - On re-entry the fixer runs again. `AppendAmendment` (`internal/loomshed/amendment.go:50`) appends without dedupe, so a successful re-recording lists the titles twice.
   - If the second run proposes no entry or goes over the cap, `route` sees an amendment record and reroutes to plan review with no committed entry behind it.
   - If the decision record was also written, a record-row recipe's `checkDarnRecord` refuses with "differs from its committed copy". That refusal is a Stuck with a way forward, but restoring the record leaves the amendment titles behind. jacquard appears to be such a recipe: my grep found `Record-Seed` and no `Discussion-Write`.
   - This is narrow, and entries are not silently lost as they were before the fix.

Tool calls used:
- One grep of `contracts/recipes/jacquard-recipe.yaml` and of `AppendAmendment` in `internal/loomshed`: my context had neither the recipe's record rows nor the amendment writer's dedupe behaviour.
