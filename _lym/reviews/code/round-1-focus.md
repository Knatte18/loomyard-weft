---
round: 1
focus:
  - "internal/beamcli/dobbyintake_realgithub_test.go, `authoredByOther`: does it state the trust rule independently of `unrecordedOpenIssuesOf`, or restate the production formula, making the verdict check tautological? Compare it with the production verdict's inputs (issue author, comment authors, token login, empty or missing author)."
  - "The test's `boardengine.ImportIssue` record step: does `ImportRequest` use the same shape the production intake path records, and does the filter in `unrecordedOpenIssuesOf` key on the recorded issue number the way the test assumes? Check that the board dir is a hubforge board and that the `LoadConfig` and `cfg.Path` set-up matches existing callers."
  - "The after-record assertion compares the listing to `before` less #5: does it stay valid when the repository gains or loses other open issues between the two reads, and does it still check that only the pinned issue dropped?"
  - "The test records issue #5 on the board: does it leave state that persists across runs, or is the board dir per-test and discarded? Check parallel safety with `t.Parallel()` and the tier gate."
  - "Test economy: one broad test now holds listing, verdict, record and filter; check that no other real-GitHub test in `internal/hubissues` or `internal/beamcli` already covers the same behavior, and that the precondition check on `ReadIssue(#5)` fails with a clear message."
  - "The doc comments and constants the diff rewrote (`realIssuesOrigin`, `realOpenPull`, `realPinnedIssue`, the `hubissues` constants comment): do they match the test's behavior and the repository's own comment conventions, and do they avoid naming the tooling that wrote the change?"
  - "Commit message and change description claims against the diff, including any `## Merge danger` section if `_lym/landing/summary.md` exists; the diff touches only tier4 test files."
---

Both changed files are tier4 real-GitHub tests, so correctness of the assertions and their independence from the code under test carry the most weight.
