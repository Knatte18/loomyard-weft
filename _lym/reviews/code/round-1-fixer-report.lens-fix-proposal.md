```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer applied as proposed (F1–F6).

**MEDIUM: the F3 scope widening, in `internal/lymcwd/enforcement_test.go` (`fabricVocabularyFailures`) and the `pattern/PATTERN-fabric-boundary.md` scope bullet. The plan check's copy of this scope still leaves out `lymnet/`.**

- `internal/planparser/vocabname.go:74` has `bareScope := first == "internal" || fabricvocab.IsDocRoot(first) || isTestName`.
- `vocabname.go:78` applies the host-identifier rule only when `first == "internal" || first == "cmd"`.
- A plan declaring a non-test member such as `lymnet/farmserve#WeftPath` or `lymnet/spawn#HostPath` therefore passes the plan check. The widened scan then rejects the implemented code under both the bare-token and host-phrase rules.
- Before the fix the two scopes agreed for `lymnet/`, since neither covered it.
- The F3 `fix` text named only the test file, so the proposal missed this twin.
- A fix adds the network module's directory to both conditions in `brokenFabricVocabularyRule`, with a row in that check's existing table test.

I found no breaking case for F1, F2, F4, F5 or F6. My search of the test files for F1 turned up no other list of `spawn` function names that needs `OutputQuiet`.

Repositories created: none.

Tool calls:
1. Grep of test files for other `spawn` name lists, and of production code for `fabricvocab.` users: my context did not show either set.
2. Read `internal/planparser/vocabname.go` lines 40–100 and grepped its test: the context had no copy of the plan check's scope.
