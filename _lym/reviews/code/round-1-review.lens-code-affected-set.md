```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens over the repoint of `TestReview_RealGitHub` from PR #2 / `dummy-r2-greet` to PR #6 / `fixture/prreview`, plus the new restore comment.

**What each change reaches, and whether it is covered**

1. **The `realNumber` change, 2 → 6** (`internal/prreview/review_realgithub_test.go:36`)
   - In-file uses at lines 72, 80, 82, 84, 85 and 100 all go through the constant. Covered.
   - The `"pr-2"` slugs in `internal/prreview/head_test.go:74,93` and `internal/battencli/leftoverpairs_integration_test.go:103` belong to in-memory fixtures and don't depend on the real PR. Not affected.
   - The `TestReview_RealGitHub` rows in `docs/research/speed/test-time-remeasure-2026-12-06/calls.tsv` are a measurement report, which is exempt. Not affected.
   - The new restore comment's own literals at lines 28 and 31 (`refs/pull/6/head`, `gh pr reopen 6`) are left wrong once line 32's fallback is used. See finding 1.

2. **The `realBranch` change, `dummy-r2-greet` → `fixture/prreview`** (`:37`)
   - In-file uses at lines 70, 72, 86, 87, 91, 93, 94 and 100 all go through the constant. Covered.
   - No other mention of `dummy-r2-greet` exists in the repository outside `_lym`/`.lym`. Covered.
   - Live state agrees: `fixture/prreview` and `refs/pull/6/head` both point at 536f1b90, and PR #6 is OPEN from `fixture/prreview` into `main`. Covered.
   - The claim that no run slug can take the name holds: `agentname.ValidateSlug` allows only `[a-z][a-z0-9-]*`, so a slash is refused (`internal/agentname/agentname.go:111-123`). Covered.

3. **The restore comment** (`:24-32`)
   - The commands work as written:
     - `git fetch &lt;url&gt; refs/pull/6/head` sets `FETCH_HEAD`.
     - `git push &lt;url&gt; FETCH_HEAD:refs/heads/fixture/prreview` creates the branch.
     - `gh pr reopen 6 --repo Knatte18/lym-test` is a valid command.
   - Repository rules:
     - PATTERN-code-conventions' named-constant rule covers code literals. The comment has to spell the URL, branch and number out in shell commands, and the code itself still names each one once, as a constant.
     - PATTERN-test-speed's tier4 description (`pattern/PATTERN-test-speed.md:16,75`) is still accurate.
   - No stencil, spec or doc names this test's fixture, and nothing in `_bolt/_lym/specs` matches.
   - Partly covered: see finding 1.

4. **Commit message and departures**
   - The message for 2b9a2aea matches the diff and the decision record. It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the record says no bug is fixed and no check is loosened.
   - The directive declares no PATTERN changes. Covered.

**Findings**

1. **LOW · consistency** · `internal/prreview/review_realgithub_test.go:32`
   - **Summary:** The fallback "open a new one … and set realNumber to its number" doesn't also say to update the restore commands. Lines 28 and 31 hard-code the number 6 (`refs/pull/6/head`, `gh pr reopen 6`), so after that fallback the comment would tell the next restorer to reopen the old PR instead of the one the constant names.
   - **Evidence:** `internal/prreview/review_realgithub_test.go:28,31,32,36`.
   - **Fix:** Have line 32 also say to change the number in the commands above, or word the commands with a placeholder tied to `realNumber`.

**Tool calls**
- grep across the repo, the bolt specs and the PATTERN test files for `TestReview_RealGitHub`, `pr-2`, `pull/2` and `fixture/prreview`. The manifest's grep didn't cover PR-number forms, specs or the PATTERN test files.
- `sed` of `internal/battencli/leftoverpairs_integration_test.go:80-105`, to check whether its `pr-2` hits the real PR. That file was not in context.

I created no throwaway repositories.
