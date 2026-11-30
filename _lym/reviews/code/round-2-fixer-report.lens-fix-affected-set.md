```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of F1 (the fabric test-size set: verdict loops, duplicate cases and references to what was deleted).

Findings left unchecked: none (F1 is the only finding).

1. **LOW**: `checkVerdicts` fold in `internal/fabriccore` leaves one same-shaped loop unfolded.
   - The `BoltPullVerdict` table (`internal/fabriccore/boltpull_test.go:84-112`) has the same name/snapshot/want shape and single return as the five folded tables. F1's proposal names "fold the repeated verdict loops".
   - It compares with `==`, so folding it into the `reflect.DeepEqual` helper would loosen the error-identity check: two distinct errors with the same text would pass. If it stays on that ground, the fixer-report should say so.
   - The other remaining verdict loops differ in shape: `codetipsettle_test.go:76` has two returns, and `reconcile_test.go:243` wraps `.Pairs`.

Otherwise the set holds:
- No Go or doc reference under `internal`, `pattern`, `cmd` or `manual` names a deleted subtest.
- `ReplayBoltForTest` still has callers in `boltreplayers_integration_test.go`.
- The measured total over the three packages is +1879/-1717, net +162, which matches the commit message. F1's net-shrink premise therefore stays open and must be reported as deferred.

Tool calls:
1. One Bash call: ran `git diff --numstat` over the range, grepped the core tables' range loops, and grepped for references to the deleted tests. My context lacked the post-commit per-file figures, the loops in the files the fixer had not opened (`codetipsettle`, `headanswer`, `pushside`), and a search for references.
