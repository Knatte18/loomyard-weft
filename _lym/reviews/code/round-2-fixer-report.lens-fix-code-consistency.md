```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F7 and F8 fixes agree with their surroundings and cover their full sets.

Findings whose set I left unchecked: none.

no findings

- **F7:** The diff from `7629bfb84` adds three new `Test` functions, and the description names all three. It also adds the `TestTentReach` rows, which the Tests section covers, the refused-prime row included. The other new funcs in the test files are helpers. The claim about refusal until re-approval is limited to linked worktrees, which matches `tentGuards` adding the code store probes only there.
- **F8:** The only rows in the repository's tests that use a missing Landlock are the two that now carry comments. Both comments match `checkStart`: without Landlock only `guard.gitWrites` and the prime refusal stand down, and a writable per-user state directory still refuses through the generic message.

Tool calls (no throwaway repository created):
1. `git diff 7629bfb84..HEAD` stat and added test funcs and rows: my context did not show the full set of tests the change adds.
2. `grep` for Landlock mentions across `internal`, `pattern`, `docs` and `contracts`: needed to find rows or comments like the F8 ones elsewhere.
3. `sed -n 190,255p internal/shuttleengine/tenter.go`: `checkStart`, which the new row comments describe, was not in my context.
