```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens, running each function and branch the diff adds or changes on a concrete case.

**Cases run**

- **`prReviewMailDeps`, the replay bindings and `pr.API`:**
  - Entry with a found record, not ended: `Status` sends GET `/repos/acme/widgets/pulls/7`. The forward scan skips exchange 0 (the rules read), matches exchange 1 (status before the edit, title `Earlier pull request title`, head `h1`), and the place moves to 2. GET `reviews?per_page=100` matches exchange 2, place 3.
  - `HeadSHA` `h1` equals `GatedHead`, so `foreignHeadHalt` is nil. `GatedHead` `h1` differs from the task head, so there is no push. Not a draft, state open.
  - `Edit` sends `{"title":"Change title","body":"Change body"}`. After `NewReplay`'s JSON-string bind, `sameBody` matches it to exchange 3. Place 4, and `entryStatus` takes the text. Correct.
  - First wake: the pending entry status is used while not due. `syncText` matches, so no edit. Correct.
  - First due poll: the forward scan from 4 matches exchange 4 (the edited status), then exchange 5 (reviews), place 6.
  - Every later poll: the forward scan from 6 meets the restore PATCH (exchange 6, not a read) and breaks. The backward scan returns 5 (reviews) and 4 (the edited GET). So every later poll reads the edited text and `syncText` edits nothing. Correct.
  - Halt row (`pr-gone`): halts at wake 1 after the entry calls, before any poll. No request goes unanswered. Correct.
  - Cleared-head row: the wake at sleep 1 forces a poll. Same exchange path as above. Correct.
  - A second PATCH of the edited text: the forward scan from 6 breaks at the restore PATCH, which has other text, so it is unanswered. A PATCH with other text is unanswered too. In both cases the `Unanswered` cleanup fails the test. Correct.
  - Placeholder collisions: `{/owner}`, `{/number}`, `{sha}`, `{+path}` and `{archive_format}` are distinct from the kit's placeholders. `compare/{base}...{head}` binds to `fixture-parent...h1`, which no client reads. The short `{head}`=`h1` is bound wherever `{head}` occurs, since `bind` has no length floor. Correct.
- **`Unanswered` cleanup ordering:**
  - The `cancel` cleanup is registered after `prReviewMailDeps` returns, so it runs first. The `Unanswered` cleanup runs after it.
  - `Call` is synchronous. The only goroutine `pause` starts runs `pr.Sleep` and is drained before `pause` returns. No request can be in flight when the cleanup runs.
  - A request the row swallows as a transient poll failure is still appended to `unanswered` inside `answer`, so it still fails the test. Correct.
- **`TestRecorder_DropsA401OnlyWhenTheSameRequestFollows`:**
  - 401 then the same path: `keep` drops the 401 because the last exchange is a 401 and matches. One 200 is left. Correct.
  - 401 then another path: `matches` is false, so both are kept. Correct.
  - A lone 401: kept. Correct.
  - Each subtest has its own `answered` counter, so parallel runs are safe.
- **`TestReplay_FailsWithTheTextTheClientReadWhenRecorded`, transport failure:**
  - The recorder stores the bare cause. `http.Client` wraps it as `Get "&lt;url&gt;": cause`.
  - The reading's text has its path replaced by `placeholdReferences` before `placeholdText` replaces the API root with `{api}`. The result is `Get "{api}repos/{owner}/{repo}/pulls/{number}": cause`.
  - The replay binds that to `http://ghrec.invalid/repos/test-org/test-tools/pulls/12`, the same URL `http.Client` wraps the replayed bare error with. Correct.
- **Same test, failed body read:** the recorder reads the body, gets the `failingBody` error, records it bare and returns `nil, err`. That is the same path as the transport failure. Correct.
- **`TestRecorderAndReplay_KeepTheHeadersGoGithubReads`:**
  - `http.Client` follows the 301 through the recorder, and both exchanges are recorded.
  - `Location` turns into `{api}repositories/42/pulls/{number}`. The longest path does not match. The second path matches at end of string, and the `7` segment becomes `{number}`.
  - `X-Dropped` is not kept. The reset value `1795955410` is not changed, because a short binding is never replaced inside a value.
  - Over the replay, go-github's `http.Client` follows the bound `Location` `http://ghrec.invalid/repositories/42/pulls/12` to exchange 2. Rate, `Retry-After` and OTP come from the final answer's headers. Correct.
- **`failingBody`:** every `Read` returns the error and `Close` returns nil. Correct.

**Findings**

None. Every case above produced the right result. No error is swallowed or misreported, and no failure path leaves state inconsistent.

The mail test's correctness depends on the wired `DriftVerdict` returning an empty section for the fixture pair. If it returned a section, the entry PATCH body would differ from the recorded `{body}`, so it would be unanswered and the cleanup would fail the test loudly. That is not a silent defect, so it is not a finding.

Tool calls:
1. `internal/landingshed/prreview.go` `wait`/`pause`, `withSection`, and the wired `DriftVerdict`. My context lacked how the wait seeds the entry status and poll time, whether any goroutine outlives `Call`, and whether the description body gains a section.
