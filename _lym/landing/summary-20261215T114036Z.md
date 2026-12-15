# Point the real-GitHub review test at a fixture pull request

`TestReview_RealGitHub` in `internal/prreview` reviews a real pull request on `Knatte18/lym-test`.
It read #2, whose head branch `dummy-r2-greet` belonged to the work of the same name.
Cancelling that work deleted the branch and closed the pull request,
and the test then failed in an unrelated change's checks.

The test now reads #6, open from `fixture/prreview` into `main`.
That branch exists for the test alone, and a slash keeps any work slug from taking its name.
The comment on the test's constants says how to restore the fixture:
push the branch back from GitHub's kept `refs/pull/6/head`, reopen #6,
or open a new pull request from the branch and set `realNumber` to its number.

## Design decisions

- No production code changes, so the changed test passes on the old code as well; the change fixes the fixture, not a defect in `prreview`.
- The fixture branch holds the same commit #2's branch held, so the pull request shows the same diff over `main`.

## Merge danger

**Door:** two-way
**Blast radius:** tests
