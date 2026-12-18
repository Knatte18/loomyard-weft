```yaml
lens: fix-code-correctness
outcome: reported
```

Task: run the `refRemovesDir` change and the `doc.go` edit through the correctness lens.

No findings.

- **Extensionless file case.** Input: ref `internal/gone/record#`, `dir` = `internal/gone`, directory missing from disk. `RefScope` returns `scope` = `internal/gone/record`, so `path.Dir(scope)` = `internal/gone` equals `dir` and the function returns true. This is the case F1 reported.
- **File ref with an extension.** `path.Dir(scope) == dir` behaves as before.
- **Directory ref.** `scope == dir` and `HasPrefix(dir, scope+"/")` are unchanged. The added `path.Dir(scope) == dir` also takes the parent away. This holds because the only caller, `removedByLaterCard`, first requires `dir` to be missing from disk.
- **Failed calls.** `RefScope` returns `ok` false for an unmapped ref or an empty unit, and the function returns false, as before. `RefMember` true still returns false, as before. A scope with no slash gives `path.Dir` = `.`. `dir` is never `.` for a listed package, and a stray match would still need `.` missing from disk.
- **Callers.** The signature is unchanged, and `removedByLaterCard` is the only caller. Dropping the `isFile` variable (`_`) leaves no unused-variable error, and the gate vet and tests passed.
- **Tests.** The fix adds no test. The review asked for none, which matches the test-economy rule. The two existing new rows from commit 0811d65 are unaffected.
- **`doc.go` line 230.** It is a comment-only change. "Numbered after" matches the `card.Number <= number` comparison in `removedByLaterCard`.

Throwaway repositories created: none.

Tool calls made:
1. `grep -A40 "^func RefScope"` in `internal/planparser`. My context did not show how `RefScope` treats an extensionless or directory ref.
