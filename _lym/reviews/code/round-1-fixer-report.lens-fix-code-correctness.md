```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round-1 fix change set.

**LOW: `internal/gatecli/scope.go#narrowDiffOnlyTiers`, the new `sc.form, sc.guardStep = scopeBase, true`. A plain `finalize` call that now plans a guard step still counts as a whole-tree call for the package time budget.**
- `newBudgetPolicy` sets `droppable: request.gate == finalize && !request.diff && request.tier0Base == ""` (`budget.go:59`). Its field comment says "a finalize call over the whole tree".
- `checkBudget` skips only vet runs (`budget.go:205`). A guard run, filtered by `-run`, gets `packageTimes: counter.PackageTimes()` like any run (`tierrun.go:487`).
- Concrete case: `finalize` over tier0 plus a `diff_only` tier1, with a guard test of tier1 in a package that has a `package_budget_exempt` entry. The guard run times only the named guard tests, comes in under the default, and prints the "exemption can go" notice, which `lym gate report` then lists. That is a false notice.
- Before the fix, a plain `finalize` call planned no guard step. The `--tier0-base` and `--diff` calls that did plan one have `droppable` false.
- It needs a guard group in a tier the call did not run whole: a `diff_only` tier0 or tier1, or a guard tier the key does not list. A hub whose only `diff_only` tier is tier4 and whose `finalize` lists tier0 and tier1 does not reach it.
- I read this from the code and did not run it. I did not check whether the counter leaves a filtered package unmeasured; `tierrun.go:487` shows no distinction at the call site.

**LOW: same lines. A `diff_only` tier whose command takes no targets is now labelled `base` and can be refused.**
- Such a tier gets a narrowed share, but `scopeInvocations` still runs it whole (`!HoldsTargets` returns `runsWhole`).
- The record then says form `base` although nothing was narrowed, if it is the only `diff_only` tier.
- `ranWhole` reads the share as not whole, so a guard group of that tier is planned, and `planTierRuns` refuses it with "the guard step runs the command of tierN, which must hold {targets} or {test_targets} and {args}". Before the fix the same call ran whole and passed.
- It needs a tier0 or tier1 with `diff_only` and no `{targets}`/`{test_targets}`, which is an odd config. `tier0BaseScope` has the same shape for tier0.

I found nothing wrong in the rest of the change set:
- **`decodeTier` refusal and its row:** correct, and the parent's red check showed the row fail with the refusal disabled.
- **Scopes row:** both `wantArgs` calls and the form assertion hold. The red check showed the first call and the form assertion fail without the new line. The second call goes through `tier0BaseScope`, which already plans the guard step.
- **`--no-carry` early return:** tiers still run whole.
- **Removed inert branch:** `allScope` has already returned the empty scope for an inert-only change, so no tier is selected.
- **`cfg.Tier(0)` failure and an empty `tier0.Dir`:** both are handled.
- **Scope form `base`:** the non-test readers I found only print it.
- **`cli.go` message and the comment edits:** they match the scan's `tier > 1` condition.

Tool calls (no throwaway repository created):
1. grep for budget and guard-step sites and `.ScopeForm` readers: my context did not show how budget treats guard runs or who reads the form.
2. `sed` of `budget.go` (`checkBudget`), `tierrun.go` (`guardStepRun`) and `runlog.go` (`TierSummaryLine`): those bodies were not in context.
3. grep for `packageTimes` and `guardStep` in `tierrun.go`: needed to see whether guard runs collect package times.
