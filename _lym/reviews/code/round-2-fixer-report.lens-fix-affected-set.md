```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, through the fix-affected-set lens, that the fix covers every member of each set-based finding.

Checked: F1 (fallback rows and live-hub tests), F3 (tree-weight call sites), F10 (places that tie figures to a commit, checked from context). Unchecked: none.

1. **LOW** — `_lym/landing/summary.md`, "Why the live-hub flows stay" (F1).
   - **Problem:** The section replaces "The package's live-hub tests of local gate calls were not examined decision by decision" with a list of five tests, so it reads as the whole set. Other tests that drive live hubs are neither listed nor said to be unexamined.
   - **Evidence:** `TestGateTest_UnsetDirFollowsTheAnchor` and `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` (`test_integration_test.go:1649`, `:1704`) and `TestGateRunner` (`:1758`) use `hubforge.CopyHub`. So do `TestGateRedFirst` (`redfirst_integration_test.go:78`), `TestGateRedFirst_Dotnet`, the Python red-first test, `TestFailureReport_ReadsARealRepository` and the detached-run rig (`newDetachRig`, `detachfront_integration_test.go:315`). The review's fix asked to name what only a live hub shows "for each live-hub flow left". Its named examples were the five listed.

2. **LOW** — `_lym/landing/summary.md`, "To check by hand" (F10).
   - **Problem:** "In the runs on the final code, without a key, tests that a gate runs also took 30 to 41 s" is now false. Those runs were on `e328e33a8`, and `cdba76bd7` changed test code after them.
   - **Evidence:** The fix updated the table's lead-in to "On `e328e33a8`, after side only; the scripted fallback rows moved after it" and left this twin sentence unchanged.

F1's fallback rows: the eight scripted rows are the review's set minus the one live crash row and the one live budget re-run that it allowed to stay. The live loop skips them and the new test picks them up.

F3: every `lightTreeUnits` site that replaced a former share matches the halved or quartered wording. The new scripted test is listed as light in both the code comment and the summary.

Tool calls:
- grep for hub-constructing sites and their enclosing functions: my context showed only some of the test files.
- grep for tree-weight call sites and their diff from the base: the pair and detach-front files were not in my context.
- grep for other gate-call helpers and integration test names: those files were not in my context.

No throwaway repositories created.
