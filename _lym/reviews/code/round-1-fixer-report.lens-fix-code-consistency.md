```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency lens on the fix change set. The list of findings whose set I left unchecked is below.

**Unchecked sets:** F2's tests under `shedrecipe`/`shedbuild`. I did not search for tests that assert the old loom wording ("in the task worktree") outside `shedadapters`. The gate passed, so none broke. F1 and F6 were not re-searched either, since their changes sit on one site each.

**Findings:**

1. **LOW — `internal/shedadapters/burlerfix.go:40`, type doc of `BurlerFixProducer`.**
   - Summary: the doc is incomplete after the F3/F6 change.
   - Evidence: it says "A gate that failed terminally halts the run at this row instead, since no fresh review round mends such a failure". It does not say that a non-budget stop archives the fixer report, so a resume re-runs the fixer. The same type doc still opens with "Both hand-backs for judgment ... are BudgetExempt", which stays true. The `Call` and `fixedExit` docs and `doc.go` do carry the budget/non-budget split, so the type doc is the only place that lags.

2. **LOW — F8 set, `contracts/recipes/motif-recipe.yaml:106` (`Discussion-Burler-Fix`).**
   - Summary: the one other `BurlerFix` row was not given a halt sentence. This is probably correct to leave.
   - Evidence: its gate comment is the generic "re-prompts the live session" text for the `discussion` validator, which has no terminal stop. The three recipes F8 named (darn, sampler, arras) all got the sentence, and the `Code-Burler-Fix` rows are the only ones with the `verify` gate.
   - No action needed unless the discussion gate can return `Terminal`.

3. **LOW — sibling producers, `internal/shedadapters/bouncer.go:1816`, `:1818` and `bouncerdecision.go:296`, `:383`.**
   - Summary: other shedadapters way-forwards still hard-code `lym loom ...`, and `bouncer.go:1816`/`:1818` still say "in the task worktree".
   - Evidence: they are outside F2's named site (the fix row's `wayForward`, plus its halt reason) and F2 named only the fix row. The summary should keep saying the rest are a follow-up. The change summary now states that only the "fix row's refusals and its halt" use the driver's verbs, so it agrees.

4. **No finding — the removed "in the task worktree" phrase.**
   - Summary: it was dropped from the fix row's `wayForward` only. `internal/loomcli/aheadwiring.go:209` still carries "... \"lym loom resume\" in the task worktree" for another producer, which is consistent with F2's scope.
   - Evidence: `grep` found only `shedadapters/burlerfix_test.go` asserting the old text, and that was updated.

**Calls made:**
1. `grep` over contracts/internal for `engine: BurlerFix` and the "re-prompts" comments. My context lacked the full row set.
2. `grep` for `loom goto`/`loom resume`/`GotoVerb`/`.Resume` across shedadapters and the rest of internal. My context lacked the sibling occurrences.
3. `grep` on motif-recipe `BurlerFix` plus `envkit.go:498-510`. My context lacked the fourth BurlerFix row and the test Env's `Resume` value.
4. `grep` on `burlerfix.go` doc lines, plus `motif-recipe.yaml:118-135`. My context lacked the motif gate comment.

No throwaway repositories created.
