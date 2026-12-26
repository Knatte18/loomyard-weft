```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of what the diff changes, as the code-correctness lens. The diff holds no code, so I ran each changed claim against the code it describes.

**List**
1. `contracts/specs/loom-plan-spec.md:359-360`, against `verifyOnce` and `unfixableCause`:
   - **Shell cannot start** (exit below 0 with a detail), on both runs: the row halts with no fixer. Correct.
   - **Gate call ended on its own error:** it halts with no fixer, and a refused scope goes to a fixer. Correct.
   - **Resource shortage only, no failing test named:** it halts. With a failing test named, it goes to a fixer. Correct.
   - **Empty log with exit code 1:** `unfixableCause` returns "", so a fixer starts. Correct.
   - **Rerun fails on budget findings alone:** `haltOnBudget` halts with no fixer, although an edit could fix it. Not covered, see finding 1.
2. `docs/hub-view.md:292-293`, against `readRecords`:
   - **Dossier written:** it is listed last, after the change description. Correct.
   - **No dossier file:** `Row` is empty, so nothing is listed. The sentence still holds.
   - **Worktree on another machine:** an error and no records, which line 295 already says.
3. `docs/shared-libs/configengine.md:173-174`, against `admitCellWrite` and `ReconcileCellNames`:
   - **Board marker absent:** the whole-hub `Ensure` is called. Correct.
   - **Board marked, worktree unmarked:** only the pair call runs, not the hub reconcile. The text's condition on the hub's file is correct.
   - **Both marked, or another key:** no reconcile. Correct.
   - **Reconcile fails or skips:** the write is refused. The text does not say so, but states nothing false.
4. `docs/overview.md:409`, against the same code:
   - **`--set` or `--unset` with the board unmarked:** the walk is called. Correct.
   - **Editor save of a cell:** nothing is reconciled, and an uncounted `@off` cell is refused. The wording is too wide, see finding 2.

**Findings**
1. **LOW, consistency**, `contracts/specs/loom-plan-spec.md:359-360`.
   - **Summary:** The new "unless no source edit can fix it" reads as the only exception, but a rerun that fails on budget findings alone (time, cost or test count) also gets no fixer. Weaver merges the parent once if baselines are missing, and otherwise halts. A source edit could fix such a failure.
   - **Evidence:** `internal/weaverengine/verify.go`, the `res.BudgetOnly()` branch of `verifyOnce`, `haltOnBudget`, and the doc comment on `verifyOutcome.Halts`. `docs/overview.md:1115-1117` describes the budget case separately.
   - **Fix:** name the budget-only case in the exception too.
2. **NIT, consistency**, `docs/overview.md:409`.
   - **Summary:** "`lym config` write of an autonomy cell that needs it" also covers an editor save, which never starts the reconcile. `configengine.md` names `--set` and `--unset` exactly.
   - **Evidence:** `internal/configcli/doc.go`, "An editor save reconciles nothing", and `refuseUncarriedOffCells` in `internal/configcli/hubwide.go`.
   - **Fix:** say "`--set` or `--unset`" in place of "write".

Tool calls: none. Throwaway repositories: none.
