```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that would fail if that behaviour broke.

**Per behaviour, the test that pins it**

1. `FetchPairTips` code-side fetch fails while origin answers: the error wraps `ErrFetchFailedLocally` and names `refs/heads/<branch>`. Pinned by `TestHubCatchUp/A_task_branch_tip_whose_object_is_empty_returns_an_error_naming_the_branch_not_ErrOriginUnreachable` (`internal/battencli/catchup_integration_test.go:114`). Its two assertions are that the error is not `ErrOriginUnreachable` and that it names the ref. It does not assert `errors.Is(err, fabricengine.ErrFetchFailedLocally)`.
2. `fetchRunForCatchUp` returns an `ErrFetchFailedLocally` error as is instead of wrapping it in `ErrOriginUnreachable`. Pinned by the same row, at its line 123.
3. `FetchRecords` fails while origin answers and names a corrupt records-store ref: none.
4. `fetchFailure` fallback when origin answers and no tip is unreadable (the `fsck` way forward, still wrapping `ErrFetchFailedLocally`): none.
5. `fetchFailure` when origin does not answer: `fetchErr` stays unchanged and the catch-up still maps it to `ErrOriginUnreachable`. Pinned by `TestHubCatchUp/An_unreachable_origin_returns_ErrOriginUnreachable_and_pushes_nothing` (`catchup_integration_test.go:92`). That row points the pair's records sibling at an unreachable URL, so `FetchRecords` then the `ls-remote` probe both fail.
6. `unreadableTips` scans `refs/remotes` as well as `refs/heads`: none. Only a `refs/heads` tip is corrupted in a test.
7. `unreadableTips` when `for-each-ref` fails (the "local refs could not be read" branch): none.
8. A pass whose catch-up returns a non-origin error exits `PassExitCatchUpRefused`. The code here is unchanged and is pinned by `owner_test.go:367` and `run_test.go:338` and `:346`.

**Findings**

- **MEDIUM · design · `internal/fabricengine/codetipsettle.go:55`**
  - Summary: the records-store path of `fetchFailure`, where `FetchRecords` fails while origin answers and names an unreadable records ref, has no test.
  - Uncovered: `FetchRecords` is the only fetch for a run whose pair is not here (`internal/battencli/catchup.go:240`) and the first fetch of `FetchPairTips`. Breaking its wrap, for example by passing `err` instead of `fetchFailure(recordsDir, err)`, fails no test.
  - Evidence: `catchup_integration_test.go:114-129` corrupts only the code worktree's tip, and `codetipsettle_integration_test.go:44-90` covers only the layout refusal.
- **LOW · design · `internal/fabricengine/codetipsettle.go:74-76`**
  - Summary: the fallback with no unreadable tip has no test row.
  - Uncovered: an answering origin with every tip intact still wraps `ErrFetchFailedLocally` and points at `git fsck`.
  - Evidence: no test refers to `ErrFetchFailedLocally` or `fsck` (grep of `internal/**/*_test.go`).
- **LOW · design · `internal/fabricengine/codetipsettle.go:83`**
  - Summary: the `refs/remotes` half of the `unreadableTips` scan has no test.
  - Uncovered: dropping `refs/remotes` from the `for-each-ref` arguments fails no test, though the change description justifies scanning both sets.
  - Evidence: the only corrupt-object row empties a `refs/heads` tip (`catchup_integration_test.go:38-39`).
- **LOW · design · `internal/battencli/catchup_integration_test.go:43-48`**
  - Summary: the new row never asserts `errors.Is(err, fabricengine.ErrFetchFailedLocally)`.
  - Uncovered: the row passes for any non-origin error that names the ref, so the sentinel contract stated in the doc comments of `FetchPairTips` and `FetchRecords` (`codetipsettle.go:30` and `:46`) is not pinned at fabric's surface.
  - Evidence: `catchup_integration_test.go:43-48`.

**Tool calls**

1. Grep for `passExitCode`, `PassExitCatchUpRefused`, `ErrFetchFailedLocally`, `fsck` and `update-ref` in the test files. My context did not show which tests pin the exit-code mapping, or whether any test refers to the new sentinel or its way-forward text.
