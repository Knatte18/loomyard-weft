```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check, challenging the reviewer's proposals that the fix carried out.

**Findings**

1. **LOW** · `cmd/lym/remoterefslock_test.go`, the new `*ast.CallExpr` case (F4, carried out as proposed).
   - **Summary:** matching only call expressions, as the review proposed, still lets the unlocked fetch through as a method value.
   - **Case:** in a non-allowlisted engine function, `fetch := repo.FetchUnderHeldRemoteRefs; fetch(args...)`, or passing `repo.FetchUnderHeldRemoteRefs` to a helper, has no `CallExpr` whose `Fun` is that selector. `args` built from `append` or variables holds no `[]string` literal with `"fetch"`, so neither arm fires and the guard passes.
   - **Evidence:** the condition is `case *ast.CallExpr: if selector, ok := n.Fun.(*ast.SelectorExpr); ok && selector.Sel.Name == unlockedFetchMethod`. F3 in this same review was exactly this escape: `gitrepo.New` passed as a function value slipped past a call-form search.
   - **Change:** flag every `*ast.SelectorExpr` whose `Sel.Name` is the method. That covers calls and method values alike. The header and doc comment would then say "use" or "reference" rather than "call".

No finding from the other proposals I challenged:
- **F2:** `updateLocalRef` keeps the overwrite. Its ref name is a constant prefix plus the slug.
- **F3:** the only `gitrepo.New` left in the engine's non-test code is `snapshotread.go:105`.
- **F7:** `Open` is `newPaired` with a fresh reader, so the replacements in `hubpull.go` and `replay.go` run the same checks.
- **F1:** `WiredNames` is the same `names` slice the change holds. `env.location` is `&c.pair`, so `locationAt` yields the same layout as before.
- **F5:** the proposed row fails when the tracked-on check is broken.

Outside my lens: `broadsync_test.go` registers `endedLedger` in the process-global replayer registry from a parallel test, and the test's comment does not name that shared state. I found no test in the package that depends on the ledger being absent.

Tool calls (4 of 6), no throwaway repositories created:
1. Read `round-1-review.md`: the exact proposal texts were not in my context after the summary.
2. Bash on `Open`, `newPaired`, the anchor env, `KeepHeldRecords` and `validRev`: these bodies were not in context.
3. Bash on replayer registration, `FetchUnderHeldRemoteRefs` callers and `gitrepo.New` references: the set of sites was not in context.
4. Bash on the anchor facts initialisation, the leftover fetch arguments and the `KeepHeldRecords` callers: these spans were not in context.
