```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set for agreement with its sibling callers, docs and tests (fix-code-consistency).

Unchecked sets: none. I reran the search for F2 (callers of `undeclaredDependencyFindings` and docs of `dependency-undeclared`) and for F3 (other line-split card-reference readers). F1, F4 and F5 are single-site changes with no set.

- **LOW**: `_lym/landing/summary.md`, `## Tests`, the bullet "`TestValidatePlan_CardChecks` gains a failing and a passing `dependency-undeclared` row". It is now stale: the fix added a second passing row, `DependencyOnDoneCardPasses` (`internal/loomshed/gates_test.go`). The same section's `TestUndeclaredDependencies` bullet lists what the rows cover but leaves out the new wrapped-list row. Evidence: summary.md lines 59–60 against the rows the fix added.

The docs at `contracts/specs/loom-plan-spec.md:146` and `contracts/stencils/loom/loom-block-plan-cards.md:83` still say "an earlier card" without "pending". That does not count as stale. They are rules for writing a plan, and at that point every card is pending. Also, `ValidateReworkPlan` and `checkPartPlan` still pass all of `plan.Cards`, so on those paths every earlier card counts as before.

Out of scope, noted only: `internal/planparser/renumber.go:665` also reads bare card references one line at a time, for the renumber verbs' prose mentions. The review did not cover that reader and the fix did not touch it.

Throwaway repositories created: none.

Tool calls:
1. Grepped `contracts` and `internal` for `dependency-undeclared` and the "names an earlier card" wording, and for the After-rewrite sentence. My context did not hold the stencil or the other spec lines.
2. Grepped `internal/planparser` for line-split readers and `cardMentionRe` uses, and `internal` for callers of `UndeclaredDependencies` and `undeclaredDependencyFindings`. My context did not hold the twin readers or the full caller list.
