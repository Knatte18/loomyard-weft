```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points of the decision record.

The decision record has no plan and no `Added after Discussion` entries, so the decisions are the goal points of the board entry under `## Goal`. No commit in the range carries a `Pattern-Departure:` trailer.

**Per change → decision**
- **C1** `internal/testkit/ghrec/testdata/pull-request-edit.json` (commit 12007759d): the new `pull-request-edit` recording. Traces to G1 (record the scenario against `Knatte18/lym-test`).
- **C2** `internal/loomcli/prreview_mail_integration_test.go` (commit 070a9dbbe): the test leaves `prkit.API` for `ghrec.NewReplay` and `pullrequest.NewWithClient`, adds the `Unanswered` cleanup, and adds the named constants `prMailRecording`, `prMailGatedHead`, `prMailTitle` and `prMailBody`. The file comment and the doc comment of `prReviewMailDeps` change with it. Traces to G2a (move the mail test onto `ghrec.Replay`). The constants are forced by that move, since the replay's bindings reuse the gated head and the description text.
- **C3** `TestRecorder_DropsA401OnlyWhenTheSameRequestFollows` in `recordings_test.go` (commit 991f00967). Traces to G2b, the dropped 401.
- **C4** `TestReplay_FailsWithTheTextTheClientReadWhenRecorded` and `failingBody` (commit 991f00967). Traces to G2b, the replayed transport-failure text and the failed body read.
- **C5** `TestRecorderAndReplay_KeepTheHeadersGoGithubReads` (commit 991f00967). Traces to G2b, the kept redirect, rate-limit and OTP headers.
- **C6** the `prkit` row in `docs/research/no-fake-other-modules/loom-landing.md` (`:187`). Forced by C2: the row records which caller has left the fake.
- **C7** commit 7593abb13, which rewraps test comments. Forced by C3–C5: it formats comments those commits added.

**Per decision → changes**
- **G1**, recording the `pull-request-edit` scenario on `Knatte18/lym-test`: built by C1.
  - The recording's `source.command` matches the board's command, with placeholders in place of the arguments.
  - The answers show a pull request whose own title and body are placeholders (`{pr-title}`, `{pr-body}`), not the scenario's text.
  - The step of closing the pull request and deleting the throwaway branch is outside the diff, so I checked it on GitHub. Pull request #4 on `Knatte18/lym-test` reads `CLOSED`, and branch `ghrec-recording-throwaway` answers 404.
  - The Bounds hold: the recording names only the sandbox repository, under placeholders.
- **G2a**, moving the PR-Review mail test onto `ghrec.Replay`: built by C2. A forced doc update lands with it as C6.
- **G2b**, covering the hand-check gaps, has four parts:
  - replayed transport-failure text: C4, `TransportFailure` row;
  - dropped 401: C3;
  - failed body read: C4, `FailedBodyRead` row;
  - kept redirect, rate-limit and OTP headers: C5.

  Every part has a change that builds it. Whether the `TransportFailure` row repeats coverage `TestRecorderAndReplay_BindTheTestsOwnValues` already had is for the code-tests lens.

**Findings**

None. Every change traces to a goal point or is forced by one, and every goal point is built.

Tool calls:
1. `gh pr view 4 --repo Knatte18/lym-test` and `gh api repos/Knatte18/lym-test/branches/ghrec-recording-throwaway`: I read the state of the throwaway pull request and branch on GitHub, because the diff cannot show G1's close-and-delete step.
