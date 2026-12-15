```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff's changes to the decisions in the record (a decision record alone, no plan).

**Decisions**
- G1 (Goal, Idea ¶1): point the test at a PR whose branch no lym run owns, named so that no run slug can take it, such as `fixture/prreview`.
- G2 (Goal, Idea ¶1): say in the test which repository and PR it needs, and how to restore them.
- A1 (Added after Discussion, parent, 2026-12-15): no bug is fixed. Repoint the constants to PR #6 (branch `fixture/prreview` on `Knatte18/lym-test`), and state in the test's comments how to restore the branch and the PR.

**Changes**
- C1: constants `realNumber` 2→6 and `realBranch` `dummy-r2-greet`→`fixture/prreview` (`internal/prreview/review_realgithub_test.go:36-37`). Traces to G1 and A1.
- C2: comment lines saying the branch exists for this test alone, that no run slug can take its name, and that cancelling or landing a run never deletes it (`review_realgithub_test.go:24-25`). Traces to G1 and G2: it says why the fixture is safe.
- C3: restore instructions (fetch `refs/pull/6/head`, push to `refs/heads/fixture/prreview`, `gh pr reopen 6`, fall back to a new PR and update `realNumber`) (`review_realgithub_test.go:26-32`). Traces to G2 and A1.

**Per decision**
- G1: built by C1 and C2.
- G2: built by C2 and C3. The repository and PR it needs are named by the existing line 23 plus the constants.
- A1: built by C1 and C3. The diff touches only a `_test.go` file and the commit claims no bug fix, so "no bug fixed" holds.

No change goes beyond the decisions, and every decision is built by a change. The diff has one file and one commit with no `Pattern-Departure:` trailer, and none is needed.

Findings: none.

Tool calls: none. I created no throwaway repositories.
