```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the fix change set, checking that siblings and cross-references of the changed text still agree.

1. **MEDIUM** — `internal/shedarbiter/budget.go` `withdrawClosedDecision`, the `Deps.WithdrawCirclingDecision` comment in `call.go`, and `shedarbiter/doc.go`: the withdraw also fires at non-budget escalations, which the stated bound excludes.
   - The `Deps` comment says "It is called only for a decision at a budget escalation that the budget rules close", and `doc.go` says "withdraws such a decision".
   - `withdrawClosedDecision` gates on `budgetPrecondition() != ""`, which also returns text when `budgetFacts` errors. `budgetFacts` returns that error before it checks `facts.Cause`.
   - So at any awaiting stop (`circling`, `decision`, `hard-cap`, `stalemate`), a failed facts read withdraws the pending decision on a hand-on. This includes a transient review-run read failure and an agent's own hand-on.
   - The question then says "the budget rules do not leave it open", although no budget rule applied.
   - The function's own comment admits the unreadable case, but not that the stop may be no budget escalation. Either gate on the cause or correct the two sibling statements and the message.

2. **LOW** — F19 reworded "only the parent" in some places and left twins:
   - `internal/shedadapters/doc.go`: "A spent budget over such an entry escalates with cause budget, so no accept passes the round without the parent."
   - `internal/shedadapters/bouncerdecision.go:143`: "Only the parent may accept such a round".
   - `internal/shedadapters/bouncer.go`, `BlockingEscalates` field comment: "the parent accepts it or orders another round", and "hands a round … to the run's parent".
   - `bouncer.go:307` ("escalates to the parent instead"), and the docs of `blockingEscalationDetail` and `blockingEscalates` ("hands to the parent", "goes to the run's parent").
   - All of these contradict the arbiter settling budget escalations, which `contracts/specs/shed-recipe-spec.md` now states.

3. **LOW** — F4 made an unreadable level count as unattended, but these still describe only the `unattended` level:
   - `internal/shedrecipe/recipe.go:93`: "Unattended reports whether the run's autonomy level is unattended".
   - `internal/shedadapters/bouncer.go:171`: the same wording on `BouncerConfig.Unattended`.
   - `internal/loomcli/circling.go`: the file header ("The unattended autonomy level narrows `accept`") and the docs of `circlingVerb` and `finalizeCirclingVerb`.
   - The refusal strings at `circling.go:143` and `:213` say "the run's beam.autonomy is unattended" even when the level only failed to read. Only the way-forward clause was reworded to cover that.

4. **LOW** — F3's count bound versus `contracts/stencils/loom/loom-template-arbiter.md`, `budget` rules:
   - The stencil says "When every one is deferred and the accept is closed, hand on".
   - The accept is now also closed when fewer findings are deferred than entries are open. If the arbiter matches two open entries to one deferred finding, "every one is deferred" holds, so it hands on although the continue may be open.
   - Nothing in the stencil says the count closes the accept for this reason. The facts list does carry the closed reason, so the effect is limited to that matching case.

Tool calls:
1. Grep of `loom-template-arbiter.md` for its budget rules: the arbiter stencil was not in my context.
2. Grep across `internal`, `contracts` and `docs` for "only the parent", "unattended" and "kind note" twins: the sibling sites were not in my context.
3. Grep of package docs and specs for budget and unattended statements: `arbiterstop/doc.go` was not in my context.
4. Spans of `arbiterstop/doc.go`, `bouncer.go`, `bouncerdecision.go` and the bouncer stencils: those comment blocks were not in my context.
