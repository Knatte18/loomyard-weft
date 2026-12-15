# Point the prreview real-GitHub test at a fixture PR of its own

`TestReview_RealGitHub` in `internal/prreview` read PR #2 of `Knatte18/lym-test`, whose head branch is `dummy-r2-greet`.
Another run owned that branch, and cancelling that run with removal closed the PR and deleted the branch.
The test then failed for an unrelated change.

The test now reads PR #6 of the same repository, whose head branch is `fixture/prreview`.
The name is chosen so that no run slug can take it, which keeps cancelling or landing a run from deleting the branch.
The diff does not check that rule; it is the intent of the name.
Only the constants `realNumber` and `realBranch` in `internal/prreview/review_realgithub_test.go` change.
The doc comment above them now says the branch exists for this test alone and how to restore it:
push it back from `refs/pull/6/head`, reopen the PR with `gh pr reopen 6`, and when that fails open a new PR from the branch and update `realNumber`.

No production code changes, and the test passes on the previous production code by design.

## To check by hand

- PR #6 on `Knatte18/lym-test` is open and its head is `fixture/prreview`, which the test needs and the diff cannot show.
- The restore commands in the comment work as written.
  They were not run.

## Merge danger

**Door:** two-way
**Blast radius:** prreview
