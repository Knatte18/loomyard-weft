```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed (F1, F3, F4, F5, F7).

Findings:

1. **MEDIUM**: the F1 change in `internal/gatecli/scope.go#narrowTiersByDir` (`tiers[number] = tierScope{}`) can let a compile break land with nothing built.
   - Case: a dotnet hub sets `diff_only: true` on tier0 and tier1, with no `shared_build`. `_lym/landing/summary.md` invites this ("and, if it wants, on tier0").
   - A task deletes or breaks a type that only non-test code uses, such as `Program.cs`. No test class names it, so the share is `noTests`.
   - Both tiers now take the empty share, so `finalize` runs no command and passes. Before the fix both ran whole and failed on the compile error.
   - The same happens on a low-risk `finalize` change, which narrows every tier. It also happens with a tier1 that `covers` tier0: the covered tier0 is dropped and tier1 runs nothing.
   - Python and TypeScript have the analogous case: a broken module that no test file imports.
   - The Go comparison in the proposal does not carry over. Go's impacted set still holds the changed package and its dependents, so they get compiled. The .NET class closure selects only test classes.
   - The fix documents the gap (`doc.go` "caught only by a tier that runs whole or has `shared_build`", and the summary's Design decisions bullet). The summary's closing paragraph still suggests `diff_only` on tier0 without that warning.
   - A change that would close it: when no tier of the call would run any command or shared build, keep the lowest one whole. The other option is to drop the "and, if it wants, on tier0" advice.

No findings on F3, F4, F5 or F7.

Further tool calls: none.
