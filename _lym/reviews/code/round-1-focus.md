---
round: 1
focus:
  - "internal/prreview/review_realgithub_test.go constants block: do realNumber (6) and realBranch (fixture/prreview) match the record's fixture (PR #6, branch fixture/prreview on Knatte18/lym-test), and does anything else in the package or repo still reference PR #2 or dummy-r2-greet?"
  - "Same file, restore comment: are the restore commands correct and runnable as written (fetch of refs/pull/6/head, push of FETCH_HEAD to refs/heads/fixture/prreview, gh pr reopen 6), and does the comment follow the repository's comment conventions (line style, wording, no stale statements)?"
  - "Does the test body or its assertions depend on properties of the old PR (title, files, commit count, head SHA) that PR #6 may not share, and are those expectations still true of the fixture described in the record?"
  - "Scope against the record: the diff should only repoint constants and document restoration, with no bug fix or other change; check the commit message states this honestly."
---

Seed pass: the diff is a single small test-file change, so the focus is on fixture-identity consistency, the restore instructions, and hidden coupling to the old PR.
