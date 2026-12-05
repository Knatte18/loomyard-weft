```yaml
lens: code-tests
outcome: reported
```

The task was the code-tests lens: check the tests that guard the diff's behaviours.

Per critical behaviour, the test that pins it:
- **The report fragment still parses and renders after Step 4.** The added text has no `{{…}}` marker, so the fill cannot break. `TestDarnSpec` renders the lead prompt with `darn.report_dir` set and checks that the report passage appears after the Step 4 heading (`internal/darnengine/spec_test.go:118`, `:251`). It would fail if the fragment stopped parsing or rendering. Covered.
- **The research-entry policy wording in `board-policy.md` and the writer guidance in `darn-fragment-report.md`.** Both are fixed prose. The rubric exempts them from needing a test, and no test should assert this wording. None.
- **The two lines added to the `internal/darnengine/doc.go` package doc.** No behaviour. None needed.
- **The embedded shipped heddle entry still loads and renders.** `internal/heddleengine/render_test.go` and `store_test.go` read the shipped entries, so a broken embed would fail them. The diff appends lines only, so the render behaviour does not change. Covered.

No test file is added or changed in the range (`git diff --stat` shows three non-test files and 22 lines added).

Findings: none.

I created no throwaway repository.

Tool calls:
1. `git diff --stat` over the range, plus a grep for tests that read the changed files and for hash lists in `heddleengine`. The manifest did not establish whether the range touches any test file, or which tests read `board-policy.md` and the report fragment.
