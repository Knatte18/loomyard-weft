```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of the diff (lens code-tests).

**Critical behaviours and the tests that pin them**

1. An add over a named origin branch makes a local branch that tracks origin at its tip, and forks and pushes nothing. Pinned by `TestAdd_WiresAPairAndRollsBackAFailedOne/MakesThePairOverANamedOriginBranch` (`internal/fabricengine/broadflows_test.go:306-342`). The core rule is pinned by `TestRemoteLeftover/Code_NamedOriginBranchAdopts`.
2. An add over a branch origin lacks is refused with nothing made. Pinned by `TestAddFlow/OriginBranchMissing` (`internal/fabriccore/add_test.go:320`) and by the absent-branch half of the broadflows subtest (`broadflows_test.go:317-320`).
3. `Review` refuses a closed, merged or fork pull request and makes no pair:
   - The closed and fork cases are pinned by the refusal loop in `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent` (`internal/prreview/review_test.go:654-674`).
   - The mapping of merged, fork, a deleted head repository and a case-insensitive owner is pinned by `TestHeadOf` (`internal/prreview/head_test.go:234-273`).
4. The review pair's records branch stays local and origin's head branch is untouched. Pinned by `review_test.go:639-641` and `broadflows_test.go:336-341`. Existing broadflows tests assert under `refs/heads/` on `RecordsBare` too (lines 195 and 307), so these assertions are not vacuous.
5. `OpenReviews` keeps an open or unreadable pull request's pair, drops a closed or merged one's, and makes no GitHub call for an empty record. Pinned by `TestOpenReviews` (`head_test.go:286-329`).
6. `DobbyOrphans` keeps an open review pair off the orphan list and lists it once its pull request closes. No test pins this.
7. `recordPair` keeps the entry of every other review pair that still stands while it drops removed ones. No test pins this.

**Findings**

- **MEDIUM**, class `design`, at `internal/battencli/leftoverpairs.go:45-51`.
  No test drives `DobbyOrphans` with a review-pair record.
  - Broken wiring would get an open review pair torn down as an orphan, or a closed one kept forever, and every test would still pass.
  - `internal/battencli/leftoverpairs_integration_test.go` is the existing `DobbyOrphans` test and has no review-pair reference. A row there with one open and one closed recorded pair would catch it.
  - Evidence: a grep of `internal/battencli/*_test.go` for `prreview` or `review-pair` finds nothing.
- **MEDIUM**, class `design`, at `internal/prreview/record.go:388-401`.
  No test pins that `recordPair` keeps the entry of another review pair that still stands.
  - If the prune dropped standing entries, the dobby would tear down an open pull request's pair as an orphan.
  - `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent` records only one pair, so its `len(rec.Pairs) != 1` check (`review_test.go:646`) cannot tell a correct prune from one that drops everything.
  - A fix: record a second pull request's pair in the same test and assert both entries remain.
- **LOW**, class `consistency`, at `internal/fabriccore/remoteleftover_test.go:183`.
  The row `NamedOriginBranchAbsent` duplicates the existing `Absent` row (line 180).
  - `JudgeWarpLeftover` returns on `tip == ""` before it reads `live` or `fromOrigin` (`internal/fabriccore/remoteleftover.go:147-149`), so both rows run the same branch.
  - Drop the new row.

No tool calls beyond one; no throwaway repository was created.

Tool calls:
- One grep for `DobbyOrphans` tests and the `RecordsBare` ref convention in `broadflows_test.go` and `hubforge`. My context had neither the battencli test files nor the existing ref assertions.
