```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out.

**MEDIUM: F2/F4 narrowing of a tier whose command takes no targets** (`internal/gatecli/scope.go`, `narrowDiffOnlyTiers`)
- Summary: a `diff_only` tier without `{targets}` or `{test_targets}` is still selected for narrowing, so the new "form base, plan a guard step" rule applies although the tier runs whole.
- Evidence: selection tests only `tier.DiffOnly && sc.forTier(number).whole`. `scopeInvocations` then returns `runsWhole, true` for such a command (`case !gateslot.HoldsTargets(tier.Command)`).
- Evidence: `ranWhole` reads `sc.forTier(run.number).whole`, which is now false, so a guard group is planned for a tier that already ran whole. If that tier holds guard tests, `planTierRuns` refuses with "the guard step runs the command of tierN, which must hold {targets} or {test_targets} and {args}". The same call passed before the fix.
- Evidence: without guard tests, the call records form `base` although every tier ran whole. That contradicts the edited `internal/gatecli/doc.go` line "one that runs every tier whole records `all`".
- Possible change: leave such a tier out of the narrowing (keeping a "runs whole" notice), or refuse `diff_only` on such a command in `decodeTier`, as F5 does for `carry: false`.

**MEDIUM: F6 rewording is false for `carry: false` tiers** (`internal/gatecli/doc.go`, the `diff_only` paragraph)
- Summary: "A change of inert files alone leaves no tier of the key anything to run, this one included" does not hold for another tier of the key that sets `carry: false`.
- Evidence: `allScope` returns `scope{form: scopeAll}` with `whole` false, and `scopeInvocations` takes `case sc.whole, tier.NoCarry: return runsWhole`. Its doc says "A tier with carry: false runs whole under every scope form but explicit targets, the empty scope included". The same holds for every tier under `--no-carry`. The `scopes_integration_test.go` rows "... and a carry: false tier beside it runs whole" cover the empty scope.
- The review proposed this wording, copying the claim in `allScope`'s doc. A fix is to limit the sentence to tiers that carry.

I built no failing case against the other proposals the fixer carried out (F1, F3, F5, F7, F8, and F4's effect on readers of the record's scope form).

Extra tool calls (2):
- Grep for `ScopeForm` and `scope_form` consumers across `internal` and `cmd`: my context only covered `gatecli`'s uses.
- Read around `scope := record.ScopeForm` in `internal/gateslot/runlog.go`: that file was not in context.

I created no throwaway repositories.
