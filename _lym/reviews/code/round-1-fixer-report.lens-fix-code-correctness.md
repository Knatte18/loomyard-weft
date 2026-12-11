Task: check the fix's code changes for correctness (the F5 reorder in `intakeClose`, and the F6 early `tentedHalt` plus the removed check in `mergeOnGitHub`).

no findings

- **F6 (`internal/landingshed/finalize.go`, `finalize_pr.go`):** The fixer dropped the `tentedHalt` call from `mergeOnGitHub`, and its doc sentence with it. That check can no longer be reached.
  - `mergeOnGitHub` has one caller, `finalize.go:706`, and that call is guarded by `landing.merge && !retried`.
  - `landing` is assigned once, from `pullRequestLanding`, and nothing reassigns it before that call. `leadsBatch` takes it by value.
  - So a tented run with `landing.merge` set always halts at the new check right after `pullRequestLanding`. That comes before `parentPushBlocks`, `mergeAndGate`, `commitParentRecords` and `recheckLock`.
  - A tented local landing, with `merge` false, still lands. The `ATentedLocalLandingLandsWithNoGitHubCall` row covers it.
  - In the tented open-PR row, the halt now comes earlier. That gives the same or fewer calls, so `wantCalls: []string{"Status 7"}` still holds, and the gate passed.
  - The `tentedHalt` calls in `landingForDecision`'s reopen and in `dropRecordedPullRequest` are unchanged. Neither sets `merge` on the path it guards, so they are still needed.
- **F5 (`internal/boardcli/intake.go`):** `checkListed` reads only the local intake record (`intakestart.go:87-97`). A tented intake strand with an issue outside its listing now gets the listing refusal. A listed issue still reaches the tent refusal before any GitHub call (`GetIssue`). A non-strand tented caller is unchanged.
- **Tests:** the fix added none, so there is nothing to red-check.
- **Throwaway repositories:** I created none.

Tool calls:
1. A `sed`/`grep` over `finalize.go` lines 575-720 and over landingshed's non-test files. It checked whether `landing` is reassigned, or `.merge` set anywhere, between `pullRequestLanding` and the `mergeOnGitHub` call. My context held only that span as read before the edit, with no search for `.merge =` assignments elsewhere.
