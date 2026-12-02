```yaml
lens: fix-code-correctness
outcome: reported
```

Fix-code-correctness lens: I found one MEDIUM finding, on the new `CountCommits` test row.

**MEDIUM — the `TipRefs` assertion passes with `TipRefs` ignored.**
- **Changed text:** `internal/gitrepo/gitreads_integration_test.go`, the `everyTip` rows in `TestGitReads/Commits`.
- **Evidence:** every branch and tag in the fixture is reachable from HEAD.
  - `main` is `second` (HEAD).
  - `side` and the tag `light` are `base`.
  - The tag `annotated` is `second`.
- With `TipRefs` dropped from `CommitQuery`, the count is still 2, so the row cannot fail.
- The fixer's red-check broke only `IgnoreMissing`, `CollapseDirs` and `Prunable`, never `TipRefs`.
- `countCommitsOriginLacks` uses `TipRefs` as a data-loss guard.
- **Fix:** give the fixture a commit reachable only from a branch other than HEAD's, and from a tag. Expect the count to include it.

Everything else holds when run by hand.
- **`checkedOutBranch`:**
  - On non-files ref storage, `SymbolicRef("HEAD")` returning an error gives `branch=""` and `detached=true`, which is the detached refusal.
  - A successful call gives `main`.
  - Files storage is unchanged.
  - Any git failure on the reftable path reads as detached; the review accepted that.
- **`remoteBranchNames`:**
  - A trailing-slash prefix lists every ref under `origin/`, including nested names like `feat/x`, and `HEAD` is skipped.
  - I checked this against a throwaway repository, and the output matches the unslashed form.
  - Neither the `checkedOutBranch` non-files branch nor `remoteBranchNames` on reftable storage has a test. A reftable test would need git 2.45 or newer, which no one has checked here.
- **`ClassifyRewrite`:**
  - `Ahead==0` is "a is in b" and `Behind==0` is "b is in a", matching `AheadBehind`'s doc.
  - An `AheadBehind` error returns zero counts alongside the error, and `ClassifyRewrite` checks `err` before using them.
  - Its only caller is `classifyRewrite` in `reflog.go`, which was updated, so no other caller breaks.
  - Equal-to-`originHead` values are removed before the loop, so `AheadBehind`'s ancestor-or-equal reading changes nothing.
  - The error test hits the new `relation` callback on its first call.
- **Worktree and `Files` rows:** the red-check showed them failing. `Prunable` and `CollapseDirs` fail visibly, and a broken `IgnoreMissing` fails the unknown-SHA row with git's "bad object" error.

**Tool calls (1 of 6):**
- One Bash call created `.scratch/gitcheck-fix-code-correctness` and ran `for-each-ref` with and without a trailing slash, because the context did not show git's prefix matching. I removed the repository with `rm -r`.
