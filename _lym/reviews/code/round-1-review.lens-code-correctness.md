```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: I ran each function, branch and error path the diff adds or changes on a concrete input, including boundary and failure cases.

**Cases run**

- **`gateslot.ProseOnly`**
  - nil or empty slice: returns false, so the gate runs the check and holds for a test. Correct, and matches the doc.
  - `["README.md","stencil.md"]`: returns true. Correct.
  - `["README.md","fix.go"]`: returns false. Correct.
  - A rename `a.go` → `a.md`: `ChangedPaths` uses `--no-renames` (`internal/gitrepo/treereads.go:169`), so it lists both `a.go` and `a.md`, and the result is false. Correct.
  - Only a `.md` file deleted: true. Correct, since the diff changes no code.
  - Only a `.go` file deleted: false. Correct.
  - `README.MD`: `path.Ext` gives `.MD`, so the result is false. This is the safe side: the check runs. Correct.
  - A file named `.md`: `path.Ext(".md")` is `.md`, so the result is true. It is a prose file, so this is correct.
  - `docs.md/x.go`: the extension is `.go`, so the result is false. Correct.
  - A submodule path with no extension (listed because of `--ignore-submodules=none`): false. Correct.
- **`exempt`, merge-base branch**
  - `mergeBase` nil: returns false and falls through to the check. Correct, and matches the doc and `Env.VerifyMergeBase`'s nil contract.
  - `mergeBase` returns an error: the gate returns an error wrapped with "read the merge base". This is not a new failure in production. The darn recipe's only `red-first` row (`contracts/recipes/darn-recipe.yaml:146`) comes after the `verify` row. The verify gate calls the same reader on every call and already returns its error (`internal/loomshed/verifygate.go:151-154`), so a read that fails here has already failed the verify gate.
  - `mergeBase` returns "": `validRev` rejects it (`treereads.go:21-22`), and the gate returns `ErrInvalidSHA` wrapped as a gate error. The error is reported, not swallowed. Correct.
  - Empty diff (HEAD equals the base): `ProseOnly` returns false, the check runs, exit 4 comes back and the gate holds. Correct.
  - A commit adds code and a later commit removes it, leaving only prose: the `base..HEAD` diff is prose-only and the gate passes. This is correct under the record's rule that the diff from the merge base changes no code.
  - The parent was merged into the branch with a recorded tip: the base is the merge base of HEAD and the merged tip, which is the merged tip itself. The diff is the task's own change plus any conflict resolution. Correct.
  - Fallback with no merge record: the base is the merge base with the parent branch (`internal/loomcli/darnwiring.go:84-104`), which is the right base. Correct.
  - Uncommitted files: the diff is commit to commit, so the working tree is ignored. The `clean` and `verify` gates run before this row and refuse a dirty tree. The label and record exemptions already pass before the dirty check, so this ordering is not new. Correct.
  - `ChangedPaths` error: returned wrapped. Correct.
- **`arrival` / `final`**
  - The tree is held, then a commit makes the diff prose-only: `exempt` runs first, clears `heldTree` in `arrival`, and the gate passes. Correct.
  - Final with the same held tree and a prose-only diff: `exempt` runs before the held-tree failure, so the gate passes. Correct.
- **Wiring**
  - `resolveRedFirstGate` passes `env.VerifyMergeBase` straight through. In production that reader is non-nil when the origin record exists (`internal/loomcli/wiring.go:765-768`) or when `wireTreeScope` sets it (`darnwiring.go:280`). Correct.
- **Test rows**
  - `gitkit.Git` trims its output (`internal/gitkit/gitkit.go:70`), so `base` is a clean SHA. The prose row expects Passed with `wantRan` false. Without the change, exit 4 would hold the gate pending and the command would have run, so the row fails without the change. Correct.
  - The code-beside-prose row expects Pending with `wantRan` true. Correct.
  - Existing rows have an empty `changed`, so the diff is empty, `ProseOnly` returns false, and their behaviour is unchanged. Correct.
  - The two other tests pass a nil `mergeBase`, so their behaviour is unchanged. Correct.

**Findings**

None.

**Tool calls**

1. Grep of the recipes' `red-first` rows, `parentMergeBase`, `gitkit.Git` and `validRev`: I needed the gate's row order, the fallback base, and how `validRev` handles an empty base. The gitkit path in this grep was wrong, so the third call is the retry.
2. Read of `gitkit.Git` and `verifygate.go:140-152`: to confirm the test's `base` is trimmed, and that the verify gate reads the same merge base first and fails on a read error.

I created no throwaway repositories.
