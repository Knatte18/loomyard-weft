```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the F1, F2 and F4 set searches. I found two stale comments and one stale doc cell.

I did not run the F3 and F5 searches. Their sets are the `TestPlanTierRuns` rows and the cover chains, and the fixer's red-checks already cover them.

**Findings**

1. **LOW, `internal/gatecli/scope.go:96`:** the `editedTiers` field comment still says the tiers are those "whose test files the change edits in a package of the scope".
   - The fix changed selection to the tiers of every test file in a package where any test file is edited.
   - The same edit also changed the `listedPackages` field comment at line 89.
   - Evidence: `grep` for "test files the change edits" returns `scope.go:96`, not updated beside `doc.go:305-319` and `cardtiers.go:84`.

2. **LOW, `internal/gatecli/scope.go:204`:** a comment still reads "It also runs each higher tier whose test files the change edits in one of those packages, over those packages."
   - That is the old file-level wording.
   - The package-level rule is now in `cardtiers.go:84` and `doc.go:308`.
   - Evidence: `grep` output above.

3. **LOW, `pattern/PATTERN-test-speed.md:13`:** the tier1 cell says "over the packages whose tier1 test files the card edits", which is narrower than the new rule.
   - A card that edits any test file in a package holding tier1 tests now runs that package's tier1 tests.
   - This matches the review's proposed text, so the fixer followed the review.
   - The tier2 row at line 14 says "runs in the keys that list it and by hand", but a non-manual tier2 is eligible at a card gate too (the F6 decision). Both rows stay stale until F6 is settled.

**Checked and clean**

- F1's unverified claim holds: no other `--card` step in `scopes_integration_test.go` expects a guard-step invocation inside an edited share.
  - The guard invocations at lines 1022, 1027 and 1034 are batch steps whose runs list tier1, so they are unaffected.
  - The fixer's tier1 run of `TestGateTest_CardScope` and `TestGateTest_GateKeyScopes` passed.
- F4: no other file carries the old "tiers the key leaves out" or "keys that list it" wording.
  - `cli.go:143` (the `--card` flag help) does not mention edited tiers, but it never did, so it is not caused by the fix.

**Tool calls (3)**
- `grep` for the old spec and pattern wording across `.md` and `.go`: my context lacked a repo-wide search for F4 siblings.
- `grep` for "edits a test file" and sibling phrasings: my context lacked a repo-wide search for F2 siblings.
- `grep` for `scopesGuardInvocation` and `TestConsumerGuard` in the gatecli tests: my context lacked the other guard-step expectations for F1's unverified claim.

I created no throwaway repositories.
