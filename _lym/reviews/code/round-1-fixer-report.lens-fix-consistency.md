```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings (fix-consistency).

1. **LOW**. Changed text: `internal/gatecli/doc.go`, in the `gate.tiers.<tier>.diff_only` paragraph: "A change of inert files alone leaves no tier of the key anything to run, this one included."
   - The sentence contradicts the Scope section of the same file for a tier with `carry: false`.
   - Evidence: "An empty scope … runs no listed tier's command, bar a tier with `carry: false`", and "A tier with `carry: false` runs whole over its `all_targets` under every scope form but explicit targets." `allScope` returns that empty scope, and `scopeInvocations` runs a `NoCarry` tier whole over it.
   - A `diff_only` tier can no longer be `carry: false`, but another tier of the same key can. Narrowing the sentence to the `diff_only` tier, or adding "bar a `carry: false` tier", closes it.
   - The older "runs no tier" lines (the `allScope` doc and the Inert paths section) have the same imprecision, but the fix did not touch them.

2. **LOW**. Changed behaviour: `narrowDiffOnlyTiers` now sets `sc.guardStep` on an `--all` scope.
   - The `scope.guardStep` field comment in `internal/gatecli/scope.go` still reads "guardStep means the scope form plans a guard step: a computed, --base or --card scope under the go scoper."
   - A narrowed `--gate` key of scope `all` with no `--base` flag now plans one too. The fix updated the matching sentence in the Guard step section of `doc.go` but not this twin.
   - `tier0BaseScope` already made the comment loose; the fix adds a second path that needs no flag.

I found no other disagreement in the key naming, the `carry: false` refusal (`gateslot/doc.go`, the template, the test row), the guard wrong-tier wording or the five-tier text.

Tool calls:
- One Bash call: grep for tier-range and scope-form twins, grep of `ScopeForm` in `gateslot/runlog.go`, and `scope.go` lines 44-80. My context held neither the search results nor the full `scope` struct comments.
